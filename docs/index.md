# BDD & Testing Guide

A complete guide to **software testing theory** and **Behavior-Driven Development (BDD)**,
grounded in a real working project: `springboot-jBehave-BDD`.

This repository is a Spring Boot 3 application (Java 21) that manages user
registrations and demonstrates how a single codebase can host **multiple layers
of automated tests** — smoke, component, integration, and regression — all
written as executable BDD specifications with **JBehave 4.8**.

## What this site covers

| Section | What you'll learn |
|---|---|
| [Theory](theory/testing-fundamentals.md) | The test pyramid, test levels, test doubles, FIRST principles, and BDD itself (Given/When/Then, the Three Amigos, living documentation). |
| [Types of Testing](testing-types/unit-testing.md) | One page per test type — what it is in theory, when to use it, and exactly how this repo implements it. |
| [JBehave in this Repo](jbehave/anatomy.md) | How `.story` files, step classes, and `JUnitStories` runners wire together; Examples tables, CSV-driven tests, and Spring integration. |
| [Guides](guides/running-tests.md) | Maven commands, profiles, CI pipeline, report locations, and best practices. |

## The application under test

```mermaid
graph LR
    subgraph "Spring Boot Application"
        UC[UserController<br/>REST /api/users]
        US[UserService]
        EUS[ExternalUserService<br/>WebClient]
        UR[UserRepository<br/>Spring Data JPA]
    end
    H2[(H2 in-memory DB)]
    JP[JSONPlaceholder API<br/>jsonplaceholder.typicode.com]

    UC --> US --> UR --> H2
    UC --> EUS --> JP
    US --> EUS
```

## The test suites at a glance

| Story file | Type | Runner | Maven profile |
|---|---|---|---|
| `user_registration.story` | Acceptance-style BDD | `UserRegistrationStoryRunner` | default `test` |
| `smoke_tests.story` | Smoke | `SmokeStoryRunner` | `-Psmoke` |
| `component_tests.story` | Component | `ComponentStoryRunner` | `-Pcomponent` |
| `integration_tests.story` | Integration | `IntegrationStoryRunner` | default `test` |
| `regression_tests.story` | Regression | `RegressionStoryRunner` | `-Pregression` |

## Quick start

```bash
# Run every JBehave story
./mvnw -Pall-jbehave test

# Or use the helper script
./run-jbehave.sh

# Run one suite
./mvnw -Psmoke test
./mvnw -Dtest=ComponentStoryRunner test
```

HTML reports are written to `target/jbehave/view/` after every run. On `main`
builds they are also published inside this site — see [Test Reports](reports.md).

## Toolchain

- **Java 21** / **Spring Boot 3.5** — application framework
- **JBehave 4.8** (`jbehave-core` + `jbehave-spring`) — BDD framework
- **JUnit 4 runner** (`JUnitStories`) — bridges stories into JUnit/Surefire
- **JUnit 5** — plain unit tests (`@SpringBootTest`, `contextLoads`)
- **H2** — in-memory database for every test (`create-drop` schema)
- **WebFlux `WebClient`** — outbound calls to JSONPlaceholder
- **WireMock, Testcontainers, Awaitility** — on the test classpath for future contract/async/container tests
