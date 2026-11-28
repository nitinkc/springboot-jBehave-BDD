# Spring + JBehave Integration

The interesting engineering problem in this repo: JBehave instantiates step
classes itself and predates Spring Boot — so how do steps get `@Autowired`
services, a database, and a `test` profile? This page explains the bridge.

## The problem

- `JUnitStories` asks an `InjectableStepsFactory` for step **instances**.
- A plain `new SmokeTestSteps()` would have `null` for every `@Autowired` field.
- The full `@SpringBootTest` JUnit-extension lifecycle doesn't automatically
  apply inside JBehave's JUnit-4 runner.

## The solution — a Spring context inside `stepsFactory()`

Each runner boots an `AnnotationConfigApplicationContext` and pulls step
*beans* out of it:

```java
@Override
public InjectableStepsFactory stepsFactory() {
    AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext();
    ctx.getEnvironment().setActiveProfiles("test");
    ctx.register(TestConfig.class);
    ctx.refresh();                                    // context is live now

    SmokeTestSteps steps = ctx.getBean(SmokeTestSteps.class);
    return new InstanceStepsFactory(configuration(), steps);
}
```

```java title="TestConfig.java"
@TestConfiguration
@ComponentScan(basePackages = "com.bookstore.jbehave")
@TestPropertySource(properties = {
        "spring.datasource.url=jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE",
        "spring.jpa.hibernate.ddl-auto=create-drop",
        "spring.jpa.show-sql=true",
        "logging.level.com.bookstore.jbehave=DEBUG"
})
public class TestConfig { }
```

Because `TestConfig` component-scans the **whole** `com.bookstore.jbehave`
package, the context contains the real application beans (`UserService`,
`UserRepository`, `WebClient`, JPA/Hibernate infra) *and* the `@Component`
step classes. Step beans are therefore fully autowired:

```java
@Component
@ContextConfiguration(classes = TestConfig.class)
@SpringBootTest
public class ComponentTestSteps {
    @Autowired private UserService userService;
    @Autowired private UserRepository userRepository;
}
```

!!! info "jbehave-spring"
    `pom.xml` also includes `org.jbehave:jbehave-spring:4.8`, which provides
    `SpringStepsFactory`/`SpringApplicationContextFactory` — an alternative
    bridge that builds steps from an existing Spring context. This repo uses
    the manual `AnnotationConfigApplicationContext` approach for explicit
    control over the active profile and registered configuration.

## Graceful step-bean loading

Larger runners load several step beans defensively — a step class that fails
to wire doesn't kill the whole suite at startup:

```java
List<Object> stepBeans = new ArrayList<>();
try {
    stepBeans.add(ctx.getBean(RegressionTestSteps.class));
} catch (Exception e) {
    log.info("RegressionTestSteps bean not available - skipping. Reason: {}",
             e.getMessage());
}
// ... repeat per step class
return new InstanceStepsFactory(configuration(), stepBeans.toArray());
```

## Scenario lifecycle hooks {#scenario-lifecycle}

```java
@BeforeScenario
public void setUp() {
    currentUser = null;
    registrationResult = null;
    retrievedUser = null;
    userService.deleteAllUsersAndFlush();   // DB isolation between scenarios
}

@AfterScenario
public void tearDown() { /* cleanup hook if needed */ }
```

| Hook | Runs | This repo uses it for |
|---|---|---|
| `@BeforeStories` / `@AfterStories` | Once per runner | — |
| `@BeforeStory` / `@AfterStory` | Once per `.story` file | — |
| `@BeforeScenario` / `@AfterScenario` | Every scenario | Reset fields + truncate users table |

**Ordering detail**: `@BeforeScenario` fires *between scenarios* — not between
`Examples:` rows of one scenario. That's why data-unique helpers
(`uniqueSuffix()`) complement, rather than replace, the cleanup hook.

## Isolation architecture

```mermaid
graph TD
    R[StoryRunner] --> C[AnnotationConfigApplicationContext<br/>profile=test]
    C --> TC[TestConfig<br/>component-scan everything]
    TC --> B1[UserService]
    TC --> B2[UserRepository → H2 mem:testdb<br/>ddl-auto=create-drop]
    TC --> B3[Step classes @Component]
    B3 -->|"@BeforeScenario<br/>deleteAllUsersAndFlush"| B2
```

Two layers of isolation:

1. **Schema level** — `create-drop` rebuilds the schema when the context starts.
2. **Row level** — explicit truncate-and-flush before every scenario.

## JUnit 4 / Surefire plumbing

```xml
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.13.2</version>
    <scope>test</scope>
</dependency>
```

```xml
<plugin>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.5.3</version>
    <dependencies>
        <dependency>
            <groupId>org.apache.maven.surefire</groupId>
            <artifactId>surefire-junit4</artifactId>
            <version>3.5.3</version>
        </dependency>
    </dependencies>
    <configuration>
        <includes>
            <include>**/*Test.java</include>
            <include>**/*Tests.java</include>
            <include>**/*StoryRunner.java</include>
        </includes>
        <argLine>--add-opens java.base/java.lang=ALL-UNNAMED</argLine>
        <jvm>${java.home}/bin/java</jvm>
    </configuration>
</plugin>
```

- `JUnitStories` is a JUnit-4 construct → explicit `junit:junit` dep +
  `surefire-junit4` provider so Surefire doesn't skip the runners under the
  JUnit-Platform.
- `--add-opens java.base/java.lang=ALL-UNNAMED` keeps JBehave's reflection
  working on Java 21's stricter module rules.
- `<jvm>${java.home}/bin/java</jvm>` guarantees the forked test JVM matches
  the compilation JVM — a subtle cause of `UnsupportedClassVersionError`.

## Key takeaways

- The pattern is: **runner → Spring context → step beans → real services**.
- Isolation comes from `create-drop` schema + `@BeforeScenario` truncation +
  unique generated data — three complementary layers.
- JBehave-on-modern-Java needs deliberate plumbing: JUnit 4 dep, the
  `surefire-junit4` provider, and `--add-opens`.
