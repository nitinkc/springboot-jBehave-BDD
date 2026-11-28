# Integration Testing

## Theory

**Integration tests** verify that two or more components — which each work in
isolation — work **correctly together**: that wiring, serialization,
transactions, and configuration are right, not just each unit's logic.

> "Tests that use one thing, tests that use several things."
> — the informal but accurate definition (K. Beck / M. Fowler discussions)

Common integration points:

| Boundary | Failure modes it exposes |
|---|---|
| Code ↔ Database | Bad mappings, broken queries, transaction bugs |
| Service ↔ HTTP API | Serialization, timeouts, error-code handling |
| Container ↔ Configuration | Missing beans, wrong profiles, bad properties |
| Module ↔ Module | Contract drift between internal layers |

## Big-bang vs. incremental

- **Big-bang** — wire everything, test everything. Simple but failures are
  hard to localize. The regression suite in this repo works this way.
- **Incremental (top-down / bottom-up / sandwich)** — integrate pairs or
  layers progressively using stubs/drivers where needed. The integration
  suite does this: each scenario targets a *specific* boundary.

## In this repository

### The story — `integration_tests.story`

```gherkin
Meta:
@integration
@external_api
@database

Narrative:
As a system integrator
I want to test system integrations
So that all components work together correctly
```

Each scenario picks one seam and proves it works:

| Scenario | Boundary under test |
|---|---|
| Database integration with H2 | `UserService` → `UserRepository` → H2 |
| External API integration with JSONPlaceholder | `ExternalUserService` → real HTTP API |
| WebClient configuration and usage | `WebClient` bean wiring, parsing, errors |
| Spring context integration | Dependency injection, profiles |
| Registration with external data enrichment | **Cross-service**: local user + remote data |
| Cross-layer integration | Controller → Service → DB → response |
| Transaction management | Commit on success, rollback on failure |
| Configuration management | Property loading, environment overrides |

### Highlight: external data enrichment

```gherkin
Scenario: User registration with external data enrichment
Given I want to register a user with external user ID "2"
When I trigger the registration process
Then the system should fetch external user data
And enrich the local user with external information
And save the combined data to database
```

This exercises the full path:

```java
ExternalUserService.getUserById(2L)
// WebClient → https://jsonplaceholder.typicode.com/users/2
// → ExternalUserDto → merged into local User → saved via JPA → H2
```

```java title="ExternalUserService.java"
public Mono<ExternalUserDto> getUserById(Long id) {
    return webClient.get()
            .uri(BASE_URL + "/users/{id}", id)
            .retrieve()
            .bodyToMono(ExternalUserDto.class)
            .timeout(TIMEOUT)                 // 10s timeout — tested behavior
            .doOnError(error -> log.error(...));
}
```

!!! warning "Integration tests hitting real APIs"
    `integration_tests.story` makes **real network calls** to
    `jsonplaceholder.typicode.com`. That maximizes realism but makes the suite
    sensitive to network availability. A common hardening pattern is to point
    `WebClientConfig` at a **WireMock** server in tests (the dependency is
    already on the classpath — see [Other Test Types → contract testing](other-types.md#contract-testing)).

### The runner — `IntegrationStoryRunner`

Loads **all four** step classes (`ComponentTestSteps`, `UserRegistrationSteps`,
`SmokeTestSteps`, plus integration steps living in the other classes) — a
reminder that step text is matched globally, so the same `Given I register
the user` wording can be shared across suites.

### Run it

```bash
./mvnw -Dtest=IntegrationStoryRunner test
```

In CI it runs as a dedicated job; reports are uploaded from `target/jbehave/**`.

## Integration vs. component vs. E2E here

```mermaid
graph LR
    subgraph Component["component_tests.story"]
        A1[UserService] --> A2[UserRepository] --> A3[(H2)]
    end
    subgraph Integration["integration_tests.story"]
        B1[Controller] --> B2[UserService] --> B3[(H2)]
        B2 --> B4[ExternalUserService] --> B5[JSONPlaceholder]
    end
    subgraph E2E["regression_tests.story (E2E-flavored)"]
        C1[REST endpoints] --> C2[full stack] --> C3[(H2)]
    end
    Component --> Integration --> E2E
```

## Key takeaways

- Integration tests exist to catch **seam bugs** — wiring, serialization,
  transactions — not business logic (that's the component suite's job).
- Test boundaries **incrementally**: one scenario per seam gives precise
  failure diagnosis.
- Prefer fakes/stubs for *unstable* external edges (WireMock, Testcontainers),
  but an occasional real-API test doubles as a free health check on the contract.
