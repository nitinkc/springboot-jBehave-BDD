# Anatomy of a JBehave Test

A JBehave suite has three moving parts that this page maps end to end:

```mermaid
graph LR
    A[".story file<br/>(business language)"] -->|"matched by regex"| B["Step class<br/>@Given/@When/@Then methods"]
    C["StoryRunner<br/>extends JUnitStories"] -->|"loads & wires"| A
    C -->|"provides"| B
    B -->|"calls real code"| D["Spring beans<br/>(UserService, repos)"]
```

## 1. The story file

Located under `src/test/resources/com/bookstore/jbehave/stories/`, loaded
via `LoadFromClasspath`. Structure:

```gherkin
Meta:
@smoke                          # ← metadata tags for filtering/grouping
@user_management

Narrative:                      # ← the "why" — As a / I want / So that
As a system administrator
I want to ensure core user functionality works
So that the basic system operations are reliable

Scenario: User count increases after registration
Given I know the current user count
When I register a new user with username "count_user"
Then the user count should increase by 1
```

| Element | Purpose |
|---|---|
| `Meta:` | Tags (`@smoke`, `@csv_test`) usable with meta-filters to select scenarios at runtime |
| `Narrative:` | Human-readable intent; links story to a business goal (skipped by the parser) |
| `Scenario:` | One atomic behavior |
| `Given` / `When` / `Then` | Arrange / Act / Assert |
| `And` / `But` | Inherit the previous keyword's role |
| `Examples:` | Parameter rows — scenario runs once per row |
| `Meta:` inside a `Scenario:` | Scenario-level tags (see `@csv_test` in `regression_tests.story`) |

## 2. Step definitions

Plain Java methods annotated to match story text. Parameters are written as
`$name` placeholders in the annotation:

```java
@Component                                   // Spring bean → autowiring works
@ContextConfiguration(classes = TestConfig.class)
@SpringBootTest
public class SmokeTestSteps {

    @Autowired
    private UserService userService;

    @When("I register a new user with username \"$username\"")
    public void whenRegisterNewUser(String username) {          // ← $username binds here
        testUser = UserRegistrationDto.builder()
                .username(username)
                .password("count123")
                .email(username + "@count.com")
                .build();
        operationResult = userService.registerUser(testUser);
    }

    @Then("the user count should increase by $increment")
    public void thenUserCountShouldIncrease(int increment) {    // ← auto type conversion to int
        assertEquals(initialCount + increment, userService.countUsers());
    }
}
```

**Matching rules**

- JBehave converts the annotated pattern to a regex; `"... $x ..."` captures
  quoted strings, unquoted ` $x ` captures bare words.
- Parameters convert automatically to `String`, `int`, `long`, `List`, and
  **`ExamplesTable`** (for in-line `|table|` arguments).
- Step matching is **global across all registered step classes** — runners in
  this repo register several step beans, so the same phrasing can be reused
  by any suite.

## 3. The runner

Every suite is a `JUnitStories` subclass — JBehave's bridge to JUnit 4 that
makes stories appear as test methods to Surefire and IDEs:

```java title="SmokeStoryRunner.java"
public class SmokeStoryRunner extends JUnitStories {

    @Override
    public Configuration configuration() {
        return new MostUsefulConfiguration()
                .useStoryLoader(new LoadFromClasspath(getClass()))
                .useStoryReporterBuilder(new StoryReporterBuilder()
                        .withDefaultFormats());
    }

    @Override
    public InjectableStepsFactory stepsFactory() {
        AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext();
        ctx.getEnvironment().setActiveProfiles("test");
        ctx.register(TestConfig.class);
        ctx.refresh();
        return new InstanceStepsFactory(configuration(),
                ctx.getBean(SmokeTestSteps.class));   // steps come from the Spring context
    }

    @Override
    protected List<String> storyPaths() {
        return Arrays.asList("com/bookstore/jbehave/stories/smoke_tests.story");
    }
}
```

| Override | Controls |
|---|---|
| `configuration()` | Story loader, reporters (`CONSOLE`/`TXT`/`HTML`), `StoryControls` (dry-run, skip-after-failure) |
| `stepsFactory()` | Which step objects JBehave can use — here, beans from a Spring `AnnotationConfigApplicationContext` |
| `storyPaths()` | Classpath paths of `.story` files to execute |

## Lifecycle hooks

Step classes can run code around scenarios:

```java
@BeforeScenario
public void setUp() {
    userService.deleteAllUsersAndFlush();   // state isolation between scenarios
}

@AfterScenario
public void tearDown() { /* cleanup */ }
```

Also available: `@BeforeStory`, `@AfterStory`, `@BeforeStories`,
`@AfterStories`, and `Lifecycle:` blocks inside story files.

## JUnit 4 plumbing

JBehave's `JUnitStories` predates JUnit 5, so `pom.xml` does two things:

```xml
<dependency> <artifactId>junit</artifactId> <version>4.13.2</version> </dependency>
```

```xml
<artifactId>maven-surefire-plugin</artifactId>
<configuration>
    <includes>
        <include>**/*StoryRunner.java</include>   <!-- runners are tests -->
    </includes>
</configuration>
<dependencies>
    <dependency>
        <artifactId>surefire-junit4</artifactId>  <!-- force the JUnit4 provider -->
    </dependency>
</dependencies>
```

Without `surefire-junit4`, JUnit-Vintage issues can silently skip every story —
that's also what `VerifyStoryResourceTest` guards.

## Execution flow

1. Surefire picks up `*StoryRunner.java` (or a `-Dtest=` selection).
2. JUnit 4 runs `JUnitStories`, which reads `storyPaths()` and parses each `.story`.
3. For every `Given/When/Then` line, JBehave searches all step-factory beans
   for a matching annotation and invokes it, injecting captured parameters.
4. `StoryReporter` writes `CONSOLE` + `TXT` + `HTML` output to `target/jbehave/`.
5. Any assertion failure marks the scenario — and the build — failed.
