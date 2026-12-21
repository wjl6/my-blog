---
title: "Java record 类学习笔记：从值相等到 Spring Boot 与 MyBatis 映射"
date: "2026-12-21"
type: note
topic: backend
tags: [java, record, spring-boot, jackson, mybatis]
slug: "java-record-classes"
summary: "用一组用户查询示例理解 Java record 的组件、构造器、值相等和浅不可变，再拆解 Spring MVC 请求响应、Jackson JSON 绑定、MyBatis 查询映射与 Lombok 迁移。"
status: draft
visibility: private
---

# Java record 类学习笔记：从值相等到 Spring Boot 与 MyBatis 映射

一个用户改了显示名，前后两次查询得到的对象还相等吗？如果要判断“是不是同一个用户”，比较稳定的用户 ID 就够了。如果要判断“页面上的资料有没有变化”，显示名也要参与比较。

**选择 `record` 的关键，是能否用声明头里的这组数据完整描述一个值。** 用户标识可以是只含 ID 的记录，用户资料可以是含 ID、显示名和年龄的另一种记录。它们表达的相等规则不同。把这件事想清楚，再来看编译器能帮我们省掉哪些代码。

本文以 Java 21 为基准。Java 14、15 分别预览了记录类，Java 16 将其正式纳入语言。Java 21 的记录模式（Record Patterns）用于拆解已有记录，声明记录类本身用 Java 16 就够了。[Java 语言版本变化](https://docs.oracle.com/en/java/javase/21/language/java-language-changes-release.html)

前五节的 Java 代码可在同一个 JDK 21 的 `jshell` 会话中依次输入，使用默认导入。后面的 Spring MVC、MyBatis 片段按各自框架的文件组织。数据均为模拟示例。

> 验证范围为 JDK 21.0.10 的 JShell 语言示例和独立的 Jackson 2.15.2 JSON 往返。Spring MVC 接口与 MyBatis 查询给出预期结果，需结合实际框架版本和配置联调。

## 一 一行声明定义了什么

```java
record User(Long id, String name, int age) {}

var first = new User(1L, "小林", 25);
var same = new User(1L, "小林", 25);
var renamed = new User(1L, "林同学", 25);

System.out.println(first.name());
System.out.println(first);
System.out.println(first == same);
System.out.println(first.equals(same));
System.out.println(first.equals(renamed));
```

JDK 21 下这段示例输出如下。

```text
小林
User[id=1, name=小林, age=25]
false
true
false
```

`record` 是声明记录类的语法，`User` 是定义出来的类，`java.lang.Record` 是所有记录类的直接父类。它仍然可以用 `new` 创建多个独立对象。括号中的 `Long id`、`String name`、`int age` 称为**记录组件**（record components）。

| 读这条声明时要找什么 | `User` 默认提供的成员 | 与普通类的区别 |
| --- | --- | --- |
| 数据存在哪里 | 每个组件有一个同名的 `private final` 实例字段 | 普通类自行决定字段和访问权限 |
| 怎样创建 | 规范构造器 `User(Long id, String name, int age)` | 普通类没有声明构造器时通常得到默认无参构造器 |
| 怎样读取 | `public Long id()`、`public String name()`、`public int age()` | 依赖 `getName()` 的调用方需要适配 |
| 怎样比较 | 默认 `equals` 比较同类记录的组件，`hashCode` 由组件值计算 | 普通类若沿用 `Object.equals`，比较的是引用身份 |
| 怎样打印 | 默认 `toString()` 包含类名、组件名和组件值 | 具体标点和格式不应当作交换协议 |

上表描述没有自定义实现时的行为。可以显式声明访问器和上述对象方法。记录类隐式为 `final`，不能声明 `extends`，不能额外增加实例字段或实例初始化块。可以声明静态字段、静态工厂、实例方法、嵌套类型，也可以实现接口。[Java 21 语言规范 §8.10](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.10)

### 用两个类型表达两种相等

```java
record UserId(Long value) {}

var names = new HashMap<UserId, String>();
names.put(new UserId(first.id()), first.name());
names.put(new UserId(renamed.id()), renamed.name());
System.out.println(names.size());
System.out.println(names.get(new UserId(1L)));
System.out.println(new HashSet<>(List.of(first, same, renamed)).size());
```

结果依次是 `1`、`林同学`、`2`。按 ID 建的映射只有一项，按完整资料去重的集合保留了两个版本。若把整份资料当缓存键，改名后查询会使用另一个键。反过来，只比较 ID 也发现不了资料变更。

即使组件完全相同，`record UserId(Long value)` 和 `record TeamId(Long value)` 仍属于不同的类。默认相等要求同一种记录类。这还能让编译器帮忙发现把团队标识传给用户查询方法的错误。

## 二 构造器决定哪些值可以存在

### 紧凑构造器先校验和整理参数

```java
record Profile(long id, String name, int age, List<String> roles) {
    /** 统一清理显示名并保存角色列表快照，避免外部修改传入的列表。 */
    public Profile {
        if (id <= 0 || age < 0) {
            throw new IllegalArgumentException("编号必须为正数，年龄不能为负数");
        }
        name = Objects.requireNonNull(name, "缺少显示名").strip();
        if (name.isEmpty()) {
            throw new IllegalArgumentException("显示名不能为空白");
        }
        roles = List.copyOf(roles);
    }

    /** 生成展示文本，保留原始名称供比较和重建使用。 */
    public String displayName() {
        return name + " (#" + id + ")";
    }

    /** 生成改名后的新资料，继续复用统一的构造校验。 */
    public Profile withName(String newName) {
        return new Profile(id, newName, age, roles);
    }
}

var profile = new Profile(1L, "  小林  ", 25, List.of("读者"));
System.out.println(profile.displayName());
System.out.println(profile.withName("林同学").name());
System.out.println(profile.name());
```

输出为 `小林 (#1)`、`林同学`、`小林`。这里同时发生了两件事。创建时清理首尾空白，改名时创建新对象，旧对象仍保留原来的名字。

紧凑构造器（compact constructor）省略参数表，参数由记录头隐式声明。这里的 `name` 是参数。构造器体正常结束后，编译器才按声明顺序把处理过的参数赋给字段。不能在紧凑构造器中手工写 `this.name = name`，也不要在这个阶段调用 `name()` 读取尚未完成初始化的字段。

```text
传入 "  小林  " → 参数 name → strip() → 校验非空 → 隐式赋给 this.name
传入 "     "   → 参数 name → strip() → 抛出异常 → 没有可返回的对象
```

### 显式规范构造器与无参重载

```java
record PageQuery(int page, int size) {
    /** 页码从 1 开始，单页上限 100 是此示例的约定。 */
    public PageQuery(int page, int size) {
        if (page < 1 || size < 1 || size > 100) {
            throw new IllegalArgumentException("分页参数超出范围");
        }
        this.page = page;
        this.size = size;
    }

    /** 未指定分页参数时，仍通过规范构造器检查默认值。 */
    public PageQuery() {
        this(1, 20);
    }
}

System.out.println(new PageQuery());
```

输出为 `PageQuery[page=1, size=20]`。有组件的记录类默认只提供匹配组件的规范构造器（canonical constructor）。只要默认值有明确含义，就可以像这里一样添加无参重载。零组件的 `record Ping() {}` 的规范构造器本身就是无参的。

| 写法 | 谁负责给组件字段赋值 | 适用场景 |
| --- | --- | --- |
| 省略规范构造器 | 编译器 | 原样接收参数 |
| 紧凑规范构造器 | 编译器在构造器体正常结束后赋值 | 校验、规范化、防御性复制 |
| 写出完整参数表的规范构造器 | 开发者在各正常路径完成赋值 | 需要明确控制赋值过程 |
| 额外的重载构造器 | 通过 `this(...)` 委托，最终到达规范构造器 | 默认值或简化创建入口 |

紧凑写法和完整写法只能选一种来定义规范构造器。完整写法的参数名和类型必须与对应组件一致，访问权限不能比记录类更窄。给 `public record` 手写规范构造器时也要写 `public`。

## 三 为什么 final 还挡不住集合被改

```java
record RoleView(List<String> roles) {}

var source = new ArrayList<>(List.of("读者"));
var shared = new RoleView(source);
var frozen = new Profile(1L, "小林", 25, source);
source.add("编辑");
System.out.println(shared.roles());
System.out.println(frozen.roles());
```

第一行打印 `[读者, 编辑]`，第二行打印 `[读者]`。两者的组件引用都没有被重新赋值。差异来自构造时是否复制了列表结构。

```text
source ────────────┐
                   ├─→ 可修改列表 [读者, 编辑]
shared.roles() ────┘

frozen.roles() ──────→ 构造时保存的不可修改列表 [读者]
```

[Java 21 List.copyOf](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html) 不接受 `null` 集合或 `null` 元素，允许空列表，返回的列表不允许增删或替换，原集合后来的结构变化也不会反映过来。它不会递归复制元素。若元素是可变对象，仍要考虑元素的所有权。

```java
var text = new StringBuilder("初稿");
var snapshot = List.copyOf(List.of(text));
text.append("已修改");
System.out.println(snapshot.get(0));
```

这里能读到 `初稿已修改`。如果只想保留创建时的文本，应在构造前把元素转换为 `String`。同理，声明为 `record` 并不能单独保证嵌套对象线程安全。

### 用作哈希键时为什么尤其危险

如果组件是可修改的列表，列表内容变化可能改变记录的 `hashCode()`。对象存入 `HashMap` 后再改动参与比较的内容，后续查找可能失败。缓存键应选取稳定的组成部分。若角色顺序与业务无关，还应先确定是否要把角色规范成集合，避免把仅顺序不同的两个列表当成不同权限条件。

### 数组还有第二个坑

```java
record Samples(int[] values) {}

var left = new Samples(new int[]{2, 4});
var right = new Samples(new int[]{2, 4});
System.out.println(left.equals(right));
System.out.println(Arrays.equals(left.values(), right.values()));
```

输出为 `false` 和 `true`。默认的记录相等使用组件自身的比较语义，数组的 `equals` 比较引用。仅在构造器里克隆数组可以切断输入别名，却不能阻止通过访问器改写内部数组，也没有解决内容比较问题。

小型值集合可以优先选用不可修改的 `List<Integer>`。确实要用数组时，构造时和读取时都要考虑复制，同时让 `equals` 与 `hashCode` 使用一致的内容比较和散列规则。

## 四 访问器需要保留可重建性

[Java 21 Record API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Record.html) 给出了一条很实用的约定。读出所有组件，再按顺序调用规范构造器，得到的对象应该与原记录相等。

```java
var rebuilt = new Profile(
    profile.id(), profile.name(), profile.age(), profile.roles()
);
System.out.println(profile.equals(rebuilt));
```

这里得到 `true`。如果重写 `name()`，让它每次都返回带编号的显示名，重建时编号就会进入原始数据。类似地，每次构造都再追加一次前缀也会破坏这条约定。

比较稳妥的分工是让构造器做可重复执行的规范化，让组件访问器返回可重建的内容，把展示、格式化、脱敏放到明确命名的方法或专用视图中。默认 `toString()` 会带出组件值，不能指望重写一个访问器就能保护整条日志。敏感请求只记录允许输出的字段。

## 五 接口、嵌套、泛型与 Java 21 记录模式

```java
interface Identifiable {
    /** 返回这条数据的稳定标识。 */
    Long id();
}

record Team(String title) {}
record UserVO(Long id, String name, Team team) implements Identifiable {}
record PageResult<T>(List<T> items, long total, PageQuery query) {
    /** 保留当前页的列表快照，总数表示筛选命中的全部记录数。 */
    public PageResult {
        items = List.copyOf(items);
        Objects.requireNonNull(query, "缺少分页条件");
        if (total < 0) {
            throw new IllegalArgumentException("总数不能为负数");
        }
    }
}
record Result<T>(T data) {}

var view = new UserVO(1L, "小林", new Team("阅读小组"));
var page = new PageResult<>(List.of(view), 1L, new PageQuery());
var result = new Result<>(page);
System.out.println(result.data().items().get(0).team().title());

Object item = view;
if (item instanceof UserVO(var id, var name, Team(var title))) {
    System.out.println(name + " · " + title);
}
```

输出为 `阅读小组` 和 `小林 · 阅读小组`。这段代码可以从四个角度阅读。

- `UserVO` 自动提供的 `Long id()` 已满足接口要求。若组件改成基本类型 `long`，返回类型就与接口不匹配。
- `Team` 是另一个记录值。Service 可以返回带团队信息的资料，也可以定义仅在某个方法里使用的局部记录来组合临时结果。
- `PageResult<T>` 同时表达当前页数据、总数和查询条件。方法只返回一个对象，调用方通过有类型的组件取得多个结果。泛型不保证 `T` 本身不可变。
- [Java 21 记录模式](https://docs.oracle.com/en/java/javase/21/language/record-patterns.html) 按声明顺序拆解组件。若 `item` 为 `null`，或内层 `team` 为 `null`，这里的嵌套模式不会匹配。需要展示无团队用户时要另设分支。

### 用静态工厂组合 Service 返回值

```java
record UserDetail(User user, Team team) {
    /** 详情必须有对应用户，团队允许缺失。 */
    public UserDetail {
        Objects.requireNonNull(user, "缺少用户资料");
    }

    /** 只组合两份已经取得的结果，查询和权限检查留在调用方。 */
    public static UserDetail of(User user, Team team) {
        return new UserDetail(user, team);
    }

    /** 将内部资料投影为页面需要的字段。 */
    public UserVO toView() {
        return new UserVO(user.id(), user.name(), team);
    }
}

var detail = UserDetail.of(first, new Team("阅读小组"));
System.out.println(detail.toView().equals(view));
```

这个例子返回 `true`。Service 可以先完成两次查询，再用 `UserDetail` 返回组合结果。上例约定用户已找到。若用户可能缺失，应在创建详情前处理该分支。把查询留给 Service，能让转换逻辑在没有数据库的情况下独立运行。

## 六 Spring Boot 中请求 DTO 和响应 VO 怎么接

下面用一个模拟的用户预览接口贯穿请求与响应。项目示例按 Spring Boot 3.5、Spring MVC 和 Jackson 2 的 JSON 绑定方式组织。DTO 指数据传输对象，VO 在本节指返回给页面的视图对象。两个名称描述用途，都可以用记录类实现。

```text
JSON 请求体
  ↓ Spring MVC 选择消息转换器
  ↓ Jackson 按属性绑定并调用构造器
PreviewRequest → 参数校验 → Controller 组装 PreviewVO
  ↓ Jackson 序列化
JSON 响应体
```

### 先单独看 JSON 往返

Jackson 2.12 加入对记录类的显式支持。可以把下面的请求和响应放进同一段 JShell 会话，需额外提供版本匹配的 `jackson-annotations`、`jackson-core`、`jackson-databind`。这里使用 2.15.2 演示默认映射，独立于 Spring Boot 的依赖管理。[Jackson 2.12 发布说明](https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.12)

```java
import com.fasterxml.jackson.databind.ObjectMapper;

record PreviewRequest(String name, Integer age) {}
record PreviewVO(String displayName, boolean adult) {}

var mapper = new ObjectMapper();
var body = "{\"age\":25,\"name\":\"小林\"}";
var request = mapper.readValue(body, PreviewRequest.class);
var response = new PreviewVO(request.name(), request.age() >= 18);
System.out.println(request);
System.out.println(mapper.writeValueAsString(response));

var missing = mapper.readValue("{\"name\":\"小林\"}", PreviewRequest.class);
System.out.println(missing.age());
```

本例用完整输入演示响应组装，最后一行单独查看缺失字段。输出如下。

```text
PreviewRequest[name=小林, age=25]
{"displayName":"小林","adult":true}
null
```

JSON 先写了 `age`，构造器先声明 `name`，结果仍然正确。默认按属性名绑定，JSON 属性顺序无关。缺少 `age` 时，此配置下包装类型 `Integer` 得到 `null`，若直接参与 `>= 18` 会因拆箱失败。显式传入 `null` 也可能得到同一结果。部分更新接口如果要区分“没传”和“明确清空”，必须保留字段是否出现的信息。

### 再接入 Spring MVC

以下片段放在同一个控制器文件中。需要 Web、JSON 和 Jakarta Bean Validation 的实现，省略包名。这里把输入合法性留给 Bean Validation，便于按字段反馈错误。示例只计算预览，不写数据库。

```java
import jakarta.validation.Valid;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class PreviewController {
    public record PreviewRequest(
        @NotBlank String name,
        @NotNull @Min(0) Integer age
    ) {}

    public record PreviewVO(String displayName, boolean adult) {}

    /** 使用已通过校验的模拟资料生成预览，18 岁仅是示例分界值。 */
    @PostMapping("/demo/preview")
    public PreviewVO preview(@Valid @RequestBody PreviewRequest input) {
        return new PreviewVO(input.name().strip(), input.age() >= 18);
    }
}
```

[Spring MVC 请求体绑定](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/web/bind/annotation/RequestBody.html) 依靠消息转换器读取请求体，[Spring Boot 3.5 的 JSON 支持](https://docs.spring.io/spring-boot/3.5/reference/features/json.html) 说明了 Jackson 的自动配置。实际项目还要核对使用的转换器、命名策略、模块和自定义异常处理。

| 模拟输入 | 预期观察点 |
| --- | --- |
| `{"age":25,"name":" 小林 "}` | 返回的 `displayName` 去掉首尾空白，`adult` 为真 |
| `{"name":"小林"}` | 默认绑定下 `age` 为空，由 `@NotNull` 拦截 |
| `{"age":-1,"name":"小林"}` | `@Min(0)` 拦截负值 |
| `{"age":"abc","name":"小林"}` | 默认无法转成整数，请求体转换阶段即失败 |

构造器中若提前抛出异常，对象就没能构造出来，后续的字段校验没有机会执行。因此，对外接口想返回字段级提示时，可以先在请求 DTO 上校验，再转换为约束更严格的内部记录。若约束必须在任何创建路径都生效，就在内部类型的构造器里保证它。[Spring MVC 请求体校验说明](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/requestbody.html)

## 七 MyBatis 查询如何把列传给构造器

数据库查询适合先从**只读投影**开始。投影只包含本次查询需要的列，写入实体仍可以保留原有的主键回填和更新方式。

假设有一张模拟的用户表，查询需要返回 ID、名称和所属组名。后两个参数恰好都是 `String`，按位置传错也可能正常执行。先把记录类放在独立文件 `UserRow.java` 中。

```java
package com.example.demo;

public record UserRow(Long id, String name, String teamName) {}
```

在对应的 MyBatis 3 Mapper XML 内显式声明构造映射。

```xml
<resultMap id="userRowMap" type="com.example.demo.UserRow" autoMapping="false">
    <constructor>
        <idArg column="user_id" javaType="java.lang.Long"/>
        <arg column="user_name" javaType="java.lang.String"/>
        <arg column="team_name" javaType="java.lang.String"/>
    </constructor>
</resultMap>

<select id="findUsers" resultMap="userRowMap">
    SELECT u.id AS user_id,
           u.team_name AS team_name,
           u.name AS user_name
    FROM demo_user u
    ORDER BY u.id
</select>
```

特意让 SQL 的第 2 列为组名。这里没有给 `arg` 写参数名，按**构造器参数顺序**排列映射，再通过 `column` 取得对应列。假如数据库返回 `1, 阅读小组, 小林`，期望构造的是 `new UserRow(1L, "小林", "阅读小组")`。验收必须检查两个字符串各自的值，只检查“查到一条记录”会漏掉静默错位。

| 映射方式 | 依赖条件 | 容易出错的位置 |
| --- | --- | --- |
| 显式 `<constructor>` | 列标签、Java 类型、参数顺序对应 | 构造器调整后漏改映射，或混用 `Long` 与 `long` |
| 显式构造参数名 | MyBatis 3.4.3 起支持，参数名须能被框架识别 | 参数改名后 XML 仍使用旧名称 |
| 自动构造映射 | 确认框架能选中目标构造器，核对按列顺序或按参数名的策略 | 同类型列互换、多构造器、别名不匹配 |

MyBatis 从 3.5.10 起提供 `argNameBasedConstructorAutoMapping`，默认值为 `false`。它控制构造器**自动映射**的选列方式。示例已经显式写了构造映射，不依赖这一开关。查阅 [MyBatis 构造器映射](https://mybatis.org/mybatis-3/sqlmap-xml.html) 和[自动映射配置](https://mybatis.org/mybatis-3/configuration.html)。

**MyBatis-Plus 的读和写要分开判断。** 自定义查询可以将结果交给记录类。如果写入后要把生成的主键、创建时间或更新时间写回同一个实例，就要核对框架写属性的路径。记录组件不能重新赋值，即使补上无参构造器也不会获得可写属性。对于依赖这些能力的实体，保留可写普通类，在查询边界转换成记录更直接。[MyBatis-Plus 自动填充示例](https://baomidou.com/en/guides/auto-fill-field/)

## 八 与 Lombok 的区别及迁移顺序

以下按默认行为比较，Lombok 注解可以通过额外注解、配置和手写方法改变生成结果。

| 比较项 | Java `record` | Lombok `@Data` | Lombok `@Value` |
| --- | --- | --- | --- |
| 类型 | Java 语言定义的记录类 | 普通类 | 默认是 final 普通类 |
| 访问器 | `name()` | 通常为 `getName()` | 通常为 `getName()` |
| 属性写入 | 组件字段为 final | 默认给非 final 字段生成 setter | 默认字段为 private final，无 setter |
| 构造 | 规范构造器 | 默认按必需参数生成，显式构造器会影响生成 | 默认生成全参构造器，显式构造器会影响生成 |
| 额外实例状态 | 必须列入组件 | 可自行定义 | 可自行定义 |
| 相等与打印 | 默认基于组件 | Lombok 生成，可另行配置 | Lombok 生成，可另行配置 |
| 集合与元素 | 需要自行管理可变内容 | 同样需要 | 同样需要 |

`@Value` 在使用体验上更接近记录类，但两者对访问器名称、类型信息和继承的约束仍有区别。见 Lombok 官方的 [@Data](https://projectlombok.org/features/Data) 与 [@Value](https://projectlombok.org/features/Value) 说明。

### 把一个现有 DTO 换成 record 前，先查五件事

1. **查创建路径。** 搜索 `new Xxx()`、setter、对象复制器和反射赋值。若数据分多步收集，先用可变对象或构建器收集，最后一次性生成记录。
2. **查读取路径。** 检查 `getName()`、`Xxx::getName`、模板表达式和只识别 JavaBean 的工具。普通 Java 调用能改名，框架读取能力要单独验证。
3. **查相等规则。** 旧类如果只按 ID 去重，迁移后改用默认组件相等会改变集合和缓存行为。可以单独抽出键类型。
4. **查传输契约。** 保存一份模拟请求、响应和查询行，分别覆盖缺失值、显式空值、同类型列调换与嵌套对象为空。增加组件时也要复查原有构造调用以及默认打印是否泄露数据。
5. **查写回与可变引用。** 核对主键回填、审计字段、集合元素、数组和并发共享。明确哪些内容在创建时就需要形成快照。

## 九 选型速查

| 要实现的功能 | 建议 | 判断依据 |
| --- | --- | --- |
| 接口查询结果、分页结果、检索命中项、统计快照 | 优先考虑记录类 | 创建时数据齐全，组件能描述整个结果 |
| 一个方法临时返回多个有关联的值 | 局部记录或小型独立记录 | 调用方能用名字访问各部分，避免按数组下标猜含义 |
| 复合 Map 键 | 选稳定且参与比较的组件 | 放入集合后相等与哈希语义应保持稳定 |
| 部分更新请求 | 明确保留字段出现状态后再选 | 只有一个可空值时可能丢失“未传”和“清空”的差别 |
| 需要多次改写、框架回填或继承基类的对象 | 优先保留普通类 | 生命周期依赖可变状态或继承 |

回到开头的问题。要知道用户是否相同，取 `UserId`。要知道资料有没有变化，比较 `User`。要给页面展示，再组装 `UserVO`。**先确定读者需要比较和保存的值，再决定记录头里放哪些组件。**
