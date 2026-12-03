---
title: "TLS 服务端证书与 CA 签发：从信任链到故障排查"
date: "2026-12-03"
type: post
category: learning
topic: backend
tags: [tls, https, pki, openssl, nginx]
slug: "tls-server-certificates-and-ca-signing"
summary: "解释 X.509 证书、CSR、CA 签发、TLS 握手与证书链校验，给出 OpenSSL 离线实验和 Nginx、Java 客户端的部署排查方法。"
status: draft
visibility: private
---

# TLS 服务端证书与 CA 签发：从信任链到故障排查

同一个 HTTPS 服务，在浏览器里可以打开，Java 客户端却报 `PKIX path building failed`。这不一定是证书过期，更换证书也未必解决。要定位问题，先区分四件事：服务端实际发了什么、调用方信任什么、访问名称是否匹配，以及服务器能否证明自己持有对应私钥。

本文以 HTTPS 的常见 TLS 1.3 证书握手为主，辅以 OpenSSL 3.6 的离线实验。所有域名和证书均为模拟；部署片段中的路径需要按实际环境替换。

## 一 一张服务端证书证明了什么

TLS 为传输提供机密性和完整性，并可验证端点身份。HTTPS 使用 TLS 保护 HTTP 通信。服务端证书通常是 X.509 证书：签发者用数字签名把一把公开密钥与证书中声明的服务身份、有效期及用途关联起来。证书可以公开分发；对应的私钥由密钥所有者保管，不在证书里。[RFC 5280：证书结构与扩展](https://www.rfc-editor.org/rfc/rfc5280.html#section-4)

| 字段 | 工程上看什么 |
| --- | --- |
| Subject 与 SAN（Subject Alternative Name） | Subject 描述证书主体；现代 TLS 服务身份校验以适用的 SAN 类型为准，不能依赖 Subject 的 CN 兜底。 |
| Issuer 与签名 | Issuer 是签发者名称。名称相同不代表签名有效，验证还需要签发者的公钥及其上级信任。 |
| Serial Number、有效期 | 序列号在同一签发者范围内标识证书；`Not Before` 和 `Not After` 用于判断当前时间是否在有效期内。 |
| 公钥与签名算法 | 公钥属于证书主体；证书签名算法描述签发者如何签这张证书。它们与连接最终使用的对称加密算法是不同的概念。 |
| Basic Constraints、Key Usage、Extended Key Usage | 可用来判断是否有 CA 资格、该密钥可做什么，以及证书是否允许用于服务端认证。 |

访问 `https://api.example.com` 时，客户端通常以 `api.example.com` 作为预期身份，核对 DNS SAN。如果直接访问 IP，并以该 IP 作为预期身份，证书要有对应的 IP SAN；把 IP 字符串填进 DNS SAN 不算匹配。DNS 解析结果也不改变客户端要验证的服务名称。常见通配符 `*.example.com` 只覆盖一级子域，例如 `api.example.com`，不覆盖 `example.com` 或 `a.b.example.com`。[RFC 9525：服务身份与匹配规则](https://www.rfc-editor.org/rfc/rfc9525.html#section-6)

## 二 CA 怎样签发证书

CA（Certificate Authority，证书认证机构）按签发政策核对申请，并用自己的签发密钥签名。典型流程是：

![CA 签发四步：本地生成密钥、提交 CSR、CA 核验后签发、部署证书和中间链](../../assets/images/tls-server-certificates/ca-issuance.svg)

*图 1：CSR 和证书会在不同角色之间传递，服务端私钥始终由密钥所有者保管。*

1. **生成密钥对。** 在服务端、证书管理系统或受控密钥设施中生成密钥。只把公钥及申请所需信息交给 CA。
2. **生成 CSR。** CSR（Certificate Signing Request，证书签名请求）包含公钥、主体等申请信息，以及申请方用对应私钥生成的签名。CSR 签名证明申请方能使用这把私钥，不能单独证明申请方控制域名。[RFC 2986：PKCS #10](https://www.rfc-editor.org/rfc/rfc2986.html#section-3)
3. **核验服务身份并签发。** 公网 CA 按政策验证域名控制权，并按证书类别核对组织信息。使用 ACME 自动签发时，HTTP-01 或 DNS-01 是常见的域名控制权验证方式。通过后 CA 签的是新证书的待签名内容，而不是把 CSR 原样盖章；收到证书后还要复核 SAN、用途和有效期。[RFC 8555：ACME 签发与挑战](https://www.rfc-editor.org/rfc/rfc8555.html#section-7)
4. **交付并部署。** CA 交付叶证书及需要的中间证书。服务端配置叶证书、匹配的私钥及中间链。申请时的 CSR 不用于在线握手。

公网证书常见三种身份审核类型。DV（Domain Validation）验证域名控制权；OV（Organization Validation）还核验组织身份；EV（Extended Validation）依据额外规则进行更细的组织身份审核。它们的区别在于审核内容，不决定某条连接的加密强度，也不能保证网站业务可信。[CA/Browser Forum：基线要求](https://cabforum.org/working-groups/server/baseline-requirements/) · [EV 指南](https://cabforum.org/working-groups/server/extended-validation/)

## 三 客户端如何建立信任

常见证书链是“叶证书 → 中间 CA → 可信根”。服务端通常发送叶证书和建链所需的中间证书；根证书通常由客户端通过自己的信任库取得。就算服务端把一张根证书发过来，也不能让它自动成为可信根。客户端会检查到本地信任锚的路径，验证签名、有效期、CA 和用途约束等，再核对预期服务身份；吊销检查的具体行为取决于客户端及其策略。[RFC 5280：证书路径验证](https://www.rfc-editor.org/rfc/rfc5280.html#section-6)

![证书信任链：服务端发送叶证书和中间证书，客户端沿签名关系找到自己信任的根，并另查 SAN](../../assets/images/tls-server-certificates/certificate-trust-chain.svg)

*图 2：蓝色部分是服务端提供的证书，绿色部分是客户端已有的信任锚。*

| 信任模式 | 信任从哪里来 | 适用边界 |
| --- | --- | --- |
| 公共 CA 签发 | 操作系统、浏览器或运行时已经信任相应根，且能构建有效路径 | 公网服务；仍需核对客户端支持的链和算法 |
| 内部 CA 签发 | 组织通过可信渠道将经核验的根分发给受管客户端 | 内部服务；要管理信任分发、续期和根轮换 |
| 自签名服务端证书 | 客户端通过独立渠道显式建立对该证书的信任 | 隔离实验或小范围受控环境；不能把网络上刚收到的证书直接设为可信 |

自签名描述的是签名关系，本身不说明密钥强度。许多根证书也是自签名的，信任来自预置或受控分发。服务器漏发中间证书时，有的客户端可能因缓存或可获得中间证书而成功；部署端应发送必要链，不能依赖这些差异。[Nginx：HTTPS 证书链](https://nginx.org/en/docs/http/configuring_https_servers.html#chains)

## 四 TLS 握手里，证书与加密各做什么

以 TLS 1.3 中使用证书的完整握手为例，职责可分成四步：

![简化的 TLS 1.3 握手时序：双方协商，服务端发送证书并证明持有私钥，双方确认握手后交换加密数据](../../assets/images/tls-server-certificates/tls-handshake.svg)

*图 3：服务端用私钥签署握手；应用数据使用派生的对称密钥。图中省略了部分握手消息。*

1. 客户端和服务端协商参数，并通常通过临时密钥交换生成共享秘密。
2. 服务端的 `Certificate` 消息发送证书链；客户端检查链和预期服务名称。
3. `CertificateVerify` 用证书对应的私钥签署与本次握手绑定的数据；`Finished` 使用由握手秘密派生的密钥确认握手记录和密钥一致。持有一份公开证书不等于能生成正确的握手签名。
4. 双方通过密钥派生得到应用流量密钥，并用对称认证加密保护应用数据。证书私钥不会直接加密每一份 HTTP 请求。会话恢复等模式也可能不再发送证书。

单向 TLS 通常是客户端验证服务端，应用仍可使用令牌等机制识别调用者。mTLS（Mutual TLS，双向 TLS）还要求客户端提交证书并证明持有相应私钥，服务端须校验客户端证书。握手通过后，应用还需把证书身份映射到主体，按业务规则判定允许调用哪些接口。[RFC 8446：握手认证](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4) · [TLS 1.3 密钥派生](https://www.rfc-editor.org/rfc/rfc8446.html#section-7.1)

## 五 用 OpenSSL 离线验证一条模拟链

下面生成“模拟根 → 模拟中间 CA → `api.example.invalid`”三张证书。命令在新建临时目录中运行，不监听端口、不访问网络、不修改系统信任库。私钥只供此次实验；生产 CA 需要独立的签发审计、密钥保护和轮换流程。[OpenSSL req](https://docs.openssl.org/3.6/man1/openssl-req/) · [OpenSSL x509](https://docs.openssl.org/3.6/man1/openssl-x509/)

```bash
(
  set -eu
  umask 077
  lab_dir=$(mktemp -d)
  cd "$lab_dir"

  cat > lab.cnf <<'EOF'
[req]
distinguished_name = dn
[dn]
[root_ca]
basicConstraints = critical, CA:TRUE, pathlen:1
keyUsage = critical, keyCertSign, cRLSign
subjectKeyIdentifier = hash
[issuing_ca]
basicConstraints = critical, CA:TRUE, pathlen:0
keyUsage = critical, keyCertSign, cRLSign
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid
[server_leaf]
basicConstraints = critical, CA:FALSE
keyUsage = critical, digitalSignature
extendedKeyUsage = serverAuth
subjectAltName = DNS:api.example.invalid
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid
EOF

  openssl req -config lab.cnf -x509 -newkey rsa:2048 -noenc -days 7 \
    -subj '/CN=Demo Root CA' -extensions root_ca -keyout root.key -out root.pem
  openssl req -config lab.cnf -new -newkey rsa:2048 -noenc \
    -subj '/CN=Demo Issuing CA' -keyout intermediate.key -out intermediate.csr
  openssl x509 -req -in intermediate.csr -CA root.pem -CAkey root.key \
    -set_serial 1 -days 5 -extfile lab.cnf -extensions issuing_ca -out intermediate.pem
  openssl req -config lab.cnf -new -newkey rsa:2048 -noenc \
    -subj '/CN=api.example.invalid' -addext 'subjectAltName=DNS:api.example.invalid' \
    -keyout server.key -out server.csr
  openssl x509 -req -in server.csr -CA intermediate.pem -CAkey intermediate.key \
    -set_serial 1 -days 3 -extfile lab.cnf -extensions server_leaf -out server.pem

  openssl x509 -in server.pem -noout -subject -issuer -dates \
    -ext subjectAltName,extendedKeyUsage
  openssl verify -CAfile root.pem -no-CApath -no-CAstore -untrusted intermediate.pem \
    -purpose sslserver -verify_hostname api.example.invalid server.pem
  printf '模拟文件位于：%s\n' "$lab_dir"
)
```

CSR 和证书分别列了 SAN：前者是申请内容，后者由模拟签发配置决定。成功时最后一条验证输出 `server.pem: OK`。进入打印出的目录后，可以对同一张叶证书再做三个反向对照：[OpenSSL verify](https://docs.openssl.org/3.6/man1/openssl-verify/)

| 只改一项 | 预期结果 |
| --- | --- |
| 去掉 `-untrusted intermediate.pem` | 找不到叶证书签发者，建链失败 |
| 把 `-verify_hostname` 的值换成 `other.example.invalid` | 能提供证书链，但服务名称不符 |
| 把 `-CAfile root.pem` 换成 `-no-CAfile`，保留其余禁用默认信任来源的选项 | 提供了中间证书，但链缺少可信根，验证失败 |

用 OpenSSL 3.6.2 实测，正确组合能通过验证，三个反向对照均按预期失败。这些检查只验证给定文件、用途和信任输入，不能证明线上端口会发送相同证书，也没有做吊销检查。实验文件用完不必保留，更不能把实验根加入日常信任库。

## 六 部署与故障排查

### Nginx 部署证书链

`fullchain.pem` 一般按“叶证书在前，中间证书按链顺序在后”拼接，通常无需加入根。`server.key` 必须与叶证书匹配。文件要对运行所需的进程可读，并限制其他用户访问；证书续期后，要确认真正终止 TLS 的入口已重新加载，尤其是前方还有负载均衡或 CDN 时。[Nginx ssl_certificate](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_certificate)

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate     /etc/nginx/tls/fullchain.pem;
    ssl_certificate_key /etc/nginx/tls/server.key;
}
```

这是 TLS 配置片段，业务路由按实际应用另加。TLS 版本策略宜在 `http` 或该监听端口的默认虚拟主机统一配置，并核对 Nginx 构建和客户端支持。部署时先用 `nginx -t` 检查配置，随后按运维流程重载，再从调用方复查实际收到的证书。[Nginx ssl_protocols](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_protocols)

`.crt`、`.cer` 或 `.pem` 后缀不能单独判断内容；PEM 文件可能装一张或多张证书，也可能是私钥。`.p12`／`.pfx` 是 PKCS #12 容器，可存私钥和证书链，也可只存受信证书；`.jks` 是 Java 密钥库格式。KeyStore 和 TrustStore 描述在应用里的用途，格式相同也可以承担不同角色。[Oracle JSSE：KeyManager 与 TrustManager](https://docs.oracle.com/en/java/javase/21/security/java-secure-socket-extension-jsse-reference-guide.html)

### 从调用方实际入口查看证书

以下命令是模板，仅在有权诊断的目标上替换示例域名后使用。`-servername` 发送 SNI，帮助服务端选择站点；`-verify_hostname` 才检查名称；`-showcerts` 展示对端发来的证书列表，而非验证后构建的路径。加 `-verify_return_error` 才会让验证错误中止连接。私有 CA 场景可加 `-verifyCAfile /path/to/verified-root.pem` 指定已核验的根；IP 身份可用 `-verify_ip`。即使工具验证通过，仍要核对 SAN，因为部分 OpenSSL 名称验证行为会兼容旧式 CN。[OpenSSL s_client](https://docs.openssl.org/3.6/man1/openssl-s_client/) · [OpenSSL 证书验证选项](https://docs.openssl.org/3.6/man1/openssl-verification-options/)

```bash
openssl s_client -connect api.example.com:443 -servername api.example.com \
  -showcerts -verify_hostname api.example.com -verify_return_error </dev/null
```

| 现象 | 先核对 |
| --- | --- |
| TCP 超时、拒绝连接，或未读到对端证书 | DNS、端口、网络路径、监听及协议模式。证书信任问题要等进入相应的握手阶段才有证据。 |
| 证书名称不匹配 | URL 的名称、发送的 SNI、实际入口所选站点及叶证书 SAN。 |
| `PKIX path building failed` 或找不到签发者 | 对端是否漏发中间证书；实际进程使用哪个信任库；能否在同一调用环境复现。 |
| 证书已过期、尚未生效或续期后仍看到旧证书 | 客户端时钟、链中各证书的日期、入口是否加载新证书，以及不同节点的证书是否一致。 |
| `certificate required` 或 mTLS 在发送客户端证书后仍失败 | 服务端是否要求客户端证书、客户端是否选到正确私钥与链、服务端是否信任其签发链。 |

本地文件也有两个常用检查：用 `openssl x509 -in server.pem -pubkey -noout` 与 `openssl pkey -in server.key -pubout` 分别提取并比较公钥，确认配对，无需打印私钥；用 `openssl x509 -in server.pem -noout -checkend 2592000` 做 30 天到期预警。后者只检查这一张文件里的到期时间，不代替线上探测、建链或生效时间检查。[OpenSSL x509](https://docs.openssl.org/3.6/man1/openssl-x509/) · [OpenSSL pkey](https://docs.openssl.org/3.6/man1/openssl-pkey/)

### Java 信任库与 IMAP 的协议边界

Java 服务连接内部 CA 签发的端点时，先从可信渠道获取 CA 证书并独立核验指纹，再按应用范围建立信任。`keytool -printcert -file verified-root.pem` 可查看指纹；确认无误后才导入。下面命令写入指定的演示信任库，不修改全局 `cacerts`。[Oracle keytool](https://docs.oracle.com/en/java/javase/21/docs/specs/man/keytool.html)

```bash
keytool -importcert -alias demo-root -file verified-root.pem \
  -keystore demo-truststore.p12 -storetype PKCS12
```

在 Java 21 的默认 SunJSSE 行为下，显式指定 `javax.net.ssl.trustStore` 会改变默认信任库选择，不会自动合并公共根。优先给特定客户端配置专用 `SSLContext`，或使用经管理的信任库并复查其他外部连接。容器内 JVM 也可能和宿主机或浏览器使用不同的信任库。根证书来源未核验时不要导入，保留证书和主机名校验。[Oracle JSSE：默认信任库行为](https://docs.oracle.com/en/java/javase/21/security/java-secure-socket-extension-jsse-reference-guide.html)

IMAP 还要确认端口采用隐式 TLS 还是 STARTTLS：常见的 IMAPS 993 端口在建立连接后直接开始 TLS；IMAP 143 如果配置为 STARTTLS，要先按 IMAP 协议协商升级，用 OpenSSL 排查时需加 `-starttls imap`。以 Angus Mail 为例，检查实际 Provider 版本并区分 `mail.imaps.*` 和 `mail.imap.*`；同时确认已启用服务端身份校验，使用 STARTTLS 时按安全要求设为必须升级。端口或协议模式用错时，导入 CA 不能解决问题。[RFC 8314：隐式 TLS](https://www.rfc-editor.org/rfc/rfc8314.html#section-3.2) · [Angus Mail IMAP 配置](https://eclipse-ee4j.github.io/angus-mail/docs/api/org.eclipse.angus.mail/org/eclipse/angus/mail/imap/package-summary.html)

最后把验收放回调用链：从实际客户端环境连接实际入口，记录对端发送的叶证书与中间链，核对目标名称、信任来源和有效期，再验证握手后的应用请求。离线验证、握手成功和业务授权分别需要各自的证据。
