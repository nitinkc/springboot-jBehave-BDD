# Repository Tour

Where everything lives and how the pieces map to one another.

## Layout

```text
springboot-jBehave-BDD/
├── pom.xml                          # deps, Surefire config, test profiles
├── run-jbehave.sh                   # convenience script → -Pall-jbehave test
├── .github/workflows/ci.yml         # per-suite CI jobs + Pages publishing
├── .run/                            # IntelliJ run configs per suite
│
├── src/main/java/com/bookstore/jbehave/
│   ├── JbehaveApplication.java      # @SpringBootApplication
│   ├── controller/UserController.java   # REST /api/users + /health
│   ├── service/UserService.java         # business logic (register/find/update/delete)
│   ├── service/ExternalUserService.java # WebClient → JSONPlaceholder
│   ├── repository/UserRepository.java   # Spring Data JPA
│   ├── model/User.java                  # JPA entity
│   ├── dto/UserRegistrationDto.java     # validated request DTO
│   ├── dto/ExternalUserDto.java
│   └── config/{WebClientConfig,OpenApiConfig}.java
│
└── src/test/
    ├── java/com/bookstore/jbehave/
    │   ├── *StoryRunner.java            # 5 JBehave runners (JUnitStories)
    │   ├── config/TestConfig.java       # @TestConfiguration + H2 props
    │   ├── steps/                       # 4 step classes
    │   ├── JbehaveApplicationTests.java # @SpringBootTest contextLoads()
    │   └── VerifyStoryResourceTest.java # classpath guard
    └── resources/
        ├── com/bookstore/jbehave/stories/  # 5 .story files
        └── testdata/                       # CSVs for data-driven regression
```

## Suite ↔ runner ↔ steps matrix

| Runner | Story | Step beans registered | Purpose |
|---|---|---|---|
| `UserRegistrationStoryRunner` | `user_registration.story` | `UserRegistrationSteps` | Canonical acceptance story |
| `SmokeStoryRunner` | `smoke_tests.story` | `SmokeTestSteps` | 5-scenario health gate |
| `ComponentStoryRunner` | `component_tests.story` | `ComponentTestSteps`, `UserRegistrationSteps`, `SmokeTestSteps` | Per-module contract + validation `Examples` |
| `IntegrationStoryRunner` | `integration_tests.story` | `ComponentTestSteps`, `UserRegistrationSteps`, `SmokeTestSteps` | DB, WebClient, context, tx boundaries |
| `RegressionStoryRunner` | `regression_tests.story` | all four incl. `RegressionTestSteps` | Lifecycle, concurrency, REST surface, CSV batch |

!!! note "Why runners register multiple step classes"
    Step matching is global — a phrase like `Given I have a user in the
    database` can resolve to any registered bean. Registering several step
    classes lets a suite reuse generic steps without duplicating methods. The
    runners also degrade gracefully: each `getBean` is wrapped in try/catch
    and skipped if unavailable.

## The test Spring context

```java title="src/test/java/com/bookstore/jbehave/config/TestConfig.java"
@TestConfiguration
@ComponentScan(basePackages = "com.bookstore.jbehave")
@TestPropertySource(properties = {
        "spring.datasource.url=jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE",
        "spring.jpa.hibernate.ddl-auto=create-drop",
        "spring.jpa.show-sql=true",
        "logging.level.com.bookstore.jbehave=DEBUG",
        "logging.level.org.springframework.web.reactive.function.client=DEBUG"
})
public class TestConfig { }
```

- `ComponentScan` picks up the *application's real beans* plus the step classes.
- `create-drop` + shared in-memory URL means every run starts with a fresh
  schema — complemented by `deleteAllUsersAndFlush()` in `@BeforeScenario`.

## Maven profiles → suites

```mermaid
graph LR
    subgraph "mvn test (default)"
        T["*Test.java / *Tests.java<br/>+ all *StoryRunner.java"]
    end
    subgraph Profiles
        P1["-Psmoke → SmokeStoryRunner"]
        P2["-Pcomponent → ComponentStoryRunner"]
        P3["-Pregression → RegressionStoryRunner"]
        P4["-Pall-jbehave → every *StoryRunner"]
    end
```

The `all-jbehave` profile exists because Surefire `<includes>` are *replaced*,
not merged, by a profile — so the profile must enumerate every runner pattern.

## Files worth reading first

1. `smoke_tests.story` — smallest complete example of story syntax.
2. `SmokeStoryRunner` — minimal runner.
3. `ComponentTestSteps` — richest step class (`ExamplesTable`, `@BeforeScenario`,
   unique-data helpers).
4. `RegressionTestSteps` — concurrency + CSV loading.
5. `pom.xml` profiles — how suites are selected per run.
