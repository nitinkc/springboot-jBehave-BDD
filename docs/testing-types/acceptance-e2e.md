# Acceptance & End-to-End Testing

## Theory

### Acceptance testing

**Acceptance tests** verify the system satisfies **business requirements** —
they formalize "what does 'done' mean?" for a feature. In agile terms they are
the executable version of a story's acceptance criteria.

- Written **from the user's perspective** ("a user registers", not "`insertRow`").
- Often produced through **ATDD** (Acceptance Test-Driven Development):
  the acceptance test is agreed with the business *before* implementation
  starts — BDD scenarios are the modern vehicle for this.
- **UAT** (User Acceptance Testing) is the manual/human variant — real users
  exercising the system before sign-off.

### End-to-end (E2E) testing

**E2E tests** exercise the **entire system through its real entry point** —
HTTP request in, through every layer, to the database and back — with as few
test doubles as possible.

| | Acceptance | E2E |
|---|---|---|
| Question | "Does it meet the business need?" | "Does the whole assembled system work?" |
| Lens | User/business behavior | Technical full-stack path |
| Typical scope | One feature's criteria | Critical user journeys |
| Overlap | Almost always both at once — an E2E test of a business flow *is* an acceptance test |

**Cost warning**: E2E tests are the slowest, most expensive, and most brittle
layer — hence the small tip of the [test pyramid](../theory/testing-fundamentals.md#the-test-pyramid).

## In this repository

### `user_registration.story` — the canonical acceptance story

This is the closest thing to a textbook ATDD artifact: written from the
*new user's* perspective, no technical vocabulary anywhere.

```gherkin
Meta:
@user_registration
@basic_functionality

Narrative:
As a new user
I want to register in the system
So that I can access the application features

Scenario: User registers with valid details
Given a user with username "john_doe" and password "password123"
And the user has email "john@example.com"
When the user registers
Then the registration should be successful
And the user should be stored in the system

Scenario: User registration with complete profile
Given a user with complete details:
|username|password|email|firstName|lastName|phoneNumber|
|jane_smith|securepass123|jane@example.com|Jane|Smith|+1987654321|
When the user registers with all details
Then the registration should be successful
And all user details should be saved correctly
```

Read it aloud — it *is* the feature's acceptance criteria:

- ✅ Register with valid details → success + persisted
- ✅ Register with complete profile → every field stored

### `UserRegistrationSteps` — the glue

```java
@Given("a user with username \"$username\" and password \"$password\"")
public void givenUserWithUsernameAndPassword(String username, String password) {
    currentUser = UserRegistrationDto.builder()
            .username(username)
            .password(password)
            .email(username + "@test.com")
            .build();
}

@Then("all user details should be saved correctly")
public void thenAllUserDetailsShouldBeSavedCorrectly() {
    User user = userService.findByUsername(currentUser.getUsername()).orElseThrow();
    assertEquals(currentUser.getUsername(), user.getUsername());
    assertEquals(currentUser.getEmail(), user.getEmail());
    assertEquals(currentUser.getFirstName(), user.getFirstName());
    assertEquals(currentUser.getLastName(), user.getLastName());
    assertEquals(currentUser.getPhoneNumber(), user.getPhoneNumber());
}
```

Notice the pattern shared by every good acceptance layer:

- Steps hold **scenario state** in fields (`currentUser`, `registrationResult`)
  — state flows `Given` → `When` → `Then` inside a single scenario.
- `@BeforeScenario` resets state *and* flushes the DB — see
  [Spring + JBehave integration](../jbehave/spring-integration.md#scenario-lifecycle).
- One `@When` method can delegate to another
  (`whenRegisterUser()` calls `whenUserRegisters()`), giving several phrasings
  of the same action for free.

### E2E-flavored scenarios

The [regression suite](regression-testing.md) contains the repo's most
E2E-shaped tests — `API endpoint comprehensive testing` exercises every REST
endpoint (`GET`, `POST`, `PUT`, `DELETE`, `/count`, `/health`) through
`UserController`, and `Cross-layer integration` walks the whole
controller → service → database → response path.

```gherkin
Then GET users endpoint should return all users
And GET user by ID endpoint should return specific user
And POST register endpoint should create new user
And PUT update endpoint should update user
And DELETE endpoint should delete user
And GET count endpoint should return user count
And GET health endpoint should return healthy status
```

!!! info "What a "fuller" E2E would add"
    A heavier E2E layer would boot the app on a random port
    (`@SpringBootTest(webEnvironment = RANDOM_PORT)` + `TestRestTemplate`) and
    use **Testcontainers** for a real database instead of H2 — both libraries
    are already on this repo's test classpath, so the upgrade path is paved.

### Run it

```bash
./mvnw -Dtest=UserRegistrationStoryRunner test
```

## Key takeaways

- Acceptance tests encode **business promises**; write them in the user's
  language (like `user_registration.story`), not the codebase's.
- E2E tests verify **assembly**; keep them few and on critical journeys —
  this repo covers that ground inside the regression suite.
- BDD collapses the two: a well-written scenario is simultaneously the
  requirement, the acceptance test, and the regression guard.
