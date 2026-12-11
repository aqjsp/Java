# Java 工程化：Maven、JUnit 与打包

Java 项目离不开构建工具。这一篇把 Maven 的目录约定、依赖管理、生命周期、JUnit 5 和打包运行串起来，目标是能独立搭出一个可测试、可交付的 Java 工程。

## 一、为什么需要构建工具

手写 `javac` 和 `java` 只能应付单文件程序。真实项目要解决：

- 依赖从哪来、版本怎么定
- 源码、资源、测试分别放哪
- 编译、测试、打包的顺序
- 不同环境怎么打出可运行的包

Maven 用一套约定把这些固定下来：**约定优于配置**。目录按约定放，插件按生命周期跑。

## 二、标准目录结构

```
demo/
├─ pom.xml
└─ src/
   ├─ main/
   │  ├─ java/com/example/App.java
   │  └─ resources/application.properties
   └─ test/
      └─ java/com/example/AppTest.java
```

- `src/main/java`：业务代码
- `src/main/resources`：配置、SQL、模板，会被打进 jar
- `src/test/java`：测试代码，不会打进产物

不要自己发明目录，IDE、CI、插件默认都认这一套。

## 三、pom.xml 最小骨架

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.example</groupId>
  <artifactId>demo</artifactId>
  <version>1.0.0</version>
  <packaging>jar</packaging>

  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <junit.version>5.10.2</junit.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>${junit.version}</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</project>
```

`groupId + artifactId + version` 是坐标，三者唯一确定一个构件。`<scope>test</scope>` 表示只在测试编译和测试运行时可见，不会打进最终产物。

## 四、依赖范围与冲突

常见 scope：

- `compile`（默认）：编译、测试、运行都可用，会传递
- `provided`：编译需要，运行时由容器提供（如 servlet-api）
- `runtime`：编译不需要，运行时需要（如 JDBC 驱动）
- `test`：只在测试阶段

依赖冲突时，Maven 采用「**最短路径优先**」，路径一样长则「先声明优先」。排查命令：

```bash
mvn dependency:tree
mvn dependency:tree -Dincludes=com.google.guava:guava
```

统一版本用 `dependencyManagement`：

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.google.guava</groupId>
      <artifactId>guava</artifactId>
      <version>33.2.1-jre</version>
    </dependency>
  </dependencies>
</dependencyManagement>
```

子模块只写 `groupId + artifactId`，不写版本，避免各写各的。

## 五、生命周期与常用命令

Maven 三套生命周期，最常用的是 `default`：

```
validate → compile → test → package → verify → install → deploy
```

```bash
mvn clean package          # 清理、编译、测试、打包
mvn test                   # 只跑测试
mvn -DskipTests package    # 跳过测试打包（应急可以，CI 不要）
mvn install                # 装到本地仓库，供其它模块依赖
mvn clean deploy           # 发布到远程仓库
```

生命周期是**顺序执行**的：跑 `package` 会先跑 `compile` 和 `test`。所以测试失败时打包会中止，这是好事。

## 六、JUnit 5 基础

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {

    @Test
    void addPositive() {
        assertEquals(3, new Calculator().add(1, 2));
    }

    @Test
    void divideByZero() {
        assertThrows(ArithmeticException.class,
                () -> new Calculator().divide(1, 0));
    }
}
```

### 6.1 前置与清理

```java
class DbTest {
    private Db db;

    @BeforeEach
    void setUp() {
        db = new Db();
    }

    @AfterEach
    void tearDown() {
        db.close();
    }
}
```

### 6.2 参数化测试

```java
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

@ParameterizedTest
@CsvSource({"1,2,3", "0,0,0", "-1,1,0"})
void add(int a, int b, int expected) {
    assertEquals(expected, new Calculator().add(a, b));
}
```

需要额外引入 `junit-jupiter-params`，`junit-jupiter` 聚合依赖里已经包含。

### 6.3 测试命名

方法名直接写清楚场景和预期：

```java
@Test
void withdraw_whenBalanceInsufficient_throws() { ... }
```

测试失败时，名字就是最好的报错信息。

## 七、打包与运行

普通 jar 默认不含依赖，直接 `java -jar` 会报 `NoClassDefFoundError`。

### 7.1 可执行 fat jar

用 `maven-shade-plugin` 把依赖一起打进去，并指定入口类：

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-shade-plugin</artifactId>
  <version>3.5.3</version>
  <executions>
    <execution>
      <phase>package</phase>
      <goals><goal>shade</goal></goals>
      <configuration>
        <transformers>
          <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
            <mainClass>com.example.App</mainClass>
          </transformer>
        </transformers>
      </configuration>
    </execution>
  </executions>
</plugin>
```

```bash
mvn clean package
java -jar target/demo-1.0.0.jar
```

### 7.2 Spring Boot 项目

用 `spring-boot-maven-plugin` 的 `repackage`，产出的 jar 自带内嵌容器，同样是 `java -jar` 运行。

## 八、常见问题

1. **编译版本不对**：优先用 `maven.compiler.release`，它同时约束源码级别和 API 级别；不要只写 `source/target`。
2. **中文乱码**：设置 `project.build.sourceEncoding=UTF-8`，并确认 IDE 文件编码一致。
3. **依赖冲突**：先 `dependency:tree` 找到重复坐标，再用 `dependencyManagement` 或 `exclusions` 收敛。
4. **测试被跳过**：检查是否用了 `-DskipTests`，或 surefire 配置了 excludes。
5. **本地仓库坏了**：删除 `~/.m2/repository` 下对应目录，重新 `mvn -U clean package`。

## 九、自测

- `compile`、`test`、`package` 的执行顺序是什么？跳过测试打包会带来什么风险？
- `provided` 和 `runtime` 分别适合什么依赖？
- 两个版本的同一个库同时出现在依赖树里，Maven 选哪个？
- 普通 jar 为什么不能直接 `java -jar`？fat jar 解决了什么？

能把这几题讲清楚，Java 项目的构建、测试和交付就有一张完整的地图了。
