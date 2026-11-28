# Smoke Testing

## Theory

**Smoke testing** (a.k.a. *Build Verification Testing*, BVT) is a small, fast
subset of tests run to answer one question:

> **"Is the build healthy enough to be worth testing further?"**

The name comes from hardware: plug it in, and if no smoke comes out, proceed
with real testing. In software, a smoke suite verifies the *critical paths only*.

**Characteristics**

- **Small** — minutes, not hours. Typically a handful of scenarios.
- **Broad but shallow** — touches every major feature once, never deeply.
- **Gatekeeper** — if smoke fails, reject the build immediately; don't waste
  QA time on a dead system.
- **Frequent** — on every deploy, every environment, every CI run.

**Smoke vs. sanity vs. regression**

| | Smoke | Sanity | Regression |
|---|---|---|---|
| Question | "Is the build alive?" | "Did this one change break its own area?" | "Did anything, anywhere, break?" |
| Scope | Critical paths, shallow | Changed feature, shallow | Whole system, deep |
| Trigger | Every build/deploy | After a targeted fix | Before release / every merge |
| Size | Tiny | Tiny | Large |

## In this repository

### The story — `smoke_tests.story`

```gherkin
Meta:
@smoke
@user_management
@high_priority

Narrative:
As a system administrator
I want to ensure core user functionality works
So that the basic system operations are reliable
```

Exactly **5 scenarios** — the minimal set proving the service is usable:

```gherkin
Scenario: Health check endpoint responds successfully
Given the user service is running
When I check the health endpoint
Then the service should respond with healthy status

Scenario: User registration with minimal valid data
Given I have a new user with username "smoke_user" and email "smoke@test.com"
When I register the user
Then the registration should be successful
And the user should be stored in the database

Scenario: User can be retrieved after registration
Scenario: System handles duplicate username gracefully
Scenario: User count increases after registration
```

Notice the deliberate coverage: **health → write → read → error path →
aggregate state**. If all five pass, the app is demonstrably alive.

### The steps — `SmokeTestSteps`

```java
@Component
@ContextConfiguration(classes = TestConfig.class)
@SpringBootTest
public class SmokeTestSteps {

    @Given("I know the current user count")
    public void givenCurrentUserCount() {
        initialCount = userService.countUsers();
    }

    @Then("the user count should increase by $increment")
    public void thenUserCountShouldIncrease(int increment) {
        finalCount = userService.countUsers();
        assertEquals(initialCount + increment, finalCount);
    }
}
```

### The runner — `SmokeStoryRunner`

```java
@Override
protected List<String> storyPaths() {
    return Arrays.asList("com/bookstore/jbehave/stories/smoke_tests.story");
}
```

### Run it

```bash
./mvnw -Psmoke test                      # Maven profile
./mvnw -Dtest=SmokeStoryRunner test      # direct
```

There's also a ready-made IntelliJ run config: `.run/Smoke.run.xml`.

## In CI — the smoke job as a gate

`.github/workflows/ci.yml` runs smoke as its own job alongside the other
suites. A common evolution is to make heavyweight suites `needs: [smoke]`
so a dead build fails the pipeline in seconds rather than burning runner
minutes on component/integration/regression jobs that can only fail:

```yaml
component:
  needs: [smoke]   # don't bother if the build is dead
```

## Key takeaways

- Smoke tests answer *"is it alive?"* — optimize for **speed and coverage
  breadth**, not depth.
- Five well-chosen scenarios beat fifty mediocre ones for this purpose.
- Run them first, everywhere: locally before pushing, in CI before the
  expensive jobs, in production after every deploy.
