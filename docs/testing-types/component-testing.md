# Component Testing

## Theory

A **component test** verifies a single component or module — here, the user
service stack — using its **real internal collaborators**, while isolating it
from *external* dependencies (other services, third-party APIs).

It sits between unit and integration testing:

```mermaid
graph BT
    U["Unit<br/>(method + mocks)"] --> C["Component<br/>(module, real internals,<br/>external edges stubbed)"]
    C --> I["Integration<br/>(multiple components)"]
    C --> E["E2E<br/>(whole system)"]
```

- *Microservice context*: a component test often means **service-level tests** —
  boot the service, stub the outside world (with WireMock or similar), drive it
  through its API.
- *This repo*: the "component" is exercised through the **service layer**
  (`UserService`) with real JPA + real H2 — every layer below the HTTP boundary
  is real.

## In this repository

### The story — `component_tests.story`

```gherkin
Meta:
@component
@user_registration
@validation

Narrative:
As a developer
I want to test individual components thoroughly
So that each component works correctly in isolation
```

Scenarios cover the component's full contract:

| Scenario | What it verifies |
|---|---|
| User registration with all valid fields | Happy path with a full `ExamplesTable` row |
| Validation for username / email / password | `Examples:`-driven boundary cases |
| User repository operations | `findByUsername`, `findByEmail`, `count`, `existsBy…` |
| User service business logic | Duplicate rejection, update, delete |

### Example: parameterised validation

```gherkin
Scenario: User registration validation for email
Given I have a user registration request with email "<email>"
When I register the user
Then the registration should <result>

Examples:
|email|result|
|invalid-email|fail with validation error|
|valid@email.com|be successful|
||fail with validation error|
```

One scenario, three executions — one per `Examples` row.

### The steps — `ComponentTestSteps`

Step classes are Spring `@Component`s autowired with the real beans:

```java
@Component
@ContextConfiguration(classes = TestConfig.class)
@SpringBootTest
public class ComponentTestSteps {

    @Autowired
    private UserService userService;      // real service

    @Autowired
    private UserRepository userRepository; // real repository + real H2
```

Two details worth copying:

- **Isolation via cleanup** — `@BeforeScenario` calls
  `userService.deleteAllUsersAndFlush()` so scenarios can't see each other's data.
- **Collision-free test data** — `uniqueSuffix()` appends a random UUID fragment
  to usernames/emails, but *deliberately not* to values meant to fail validation
  (so `"ab"` stays two characters and fails as designed):

```java
if (len >= 3 && len <= 50) {
    finalUsername = username + uniqueSuffix();  // valid → make unique
} // else keep as-is to trigger validation
```

### The runner — `ComponentStoryRunner`

```java
@Override
protected List<String> storyPaths() {
    return List.of("com/bookstore/jbehave/stories/component_tests.story");
}
```

Plus a `MostUsefulConfiguration` with `CONSOLE`, `TXT`, and `HTML` reporters.

### Run it

```bash
./mvnw -Pcomponent test            # via Maven profile
./mvnw -Dtest=ComponentStoryRunner test   # directly
```

## Component tests vs. unit tests in this codebase

| | Classic unit test | This repo's component test |
|---|---|---|
| `UserRepository` | Mocked | Real, against H2 |
| JPA mappings | Untested | Verified for real |
| Speed | ~1 ms | ~100 ms–1 s |
| Confidence in persistence | Low | High |

Using H2 as a **fake** makes the component layer cheap enough to substitute
for a large chunk of the unit-test layer — a common and defensible trade-off
for CRUD-style services where most defects live in mappings and queries.

## Key takeaways

- Component tests verify a module's contract with **real internals**.
- External edges stay controlled (here the external API scenarios live in the
  [integration suite](integration-testing.md) instead).
- `Examples:` tables + per-scenario cleanup make BDD a natural fit for the
  many-inputs-one-contract shape of component testing.
