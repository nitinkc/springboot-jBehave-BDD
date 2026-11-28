# Best Practices

Field-tested rules for writing BDD suites that stay readable, stable, and
cheap to maintain — each demonstrated by this repo.

## Writing scenarios

**✅ Write declaratively — what, not how.**

```gherkin
# GOOD — business outcome
Then the registration should be successful

# BAD — implementation detail leaked into the story
Then the response JSON field "status" should equal "ok"
```

**✅ One `When` per scenario** — you're testing a single behavior.
(Lifecycle flows — register → update → delete — legitimately chain `When`s
because the *sequence* is the behavior; see `regression_tests.story`.)

**✅ Use the ubiquitous language.** `user_registration.story` says *"a user
registers"*, not *"a POST is sent"*. If a stakeholder can't read it, it's not
BDD — it's a scripted test wearing a costume.

**✅ Prefer `Examples:` tables for boundary matrices.** Three rows documenting
username min/max/valid are worth more than three separate scenarios — the
table *is* the specification.

```gherkin
Examples:
|username|result|
|ab|fail with validation error|          # below min
|valid_user|be successful|               # normal
|user_with_very_long_name_...|fail with validation error|  # above max
```

## Keeping tests independent

**✅ Clean shared state per scenario.**

```java
@BeforeScenario
public void setUp() {
    userService.deleteAllUsersAndFlush();
}
```

**✅ Generate unique data** rather than relying on cleanup alone — required
for `Examples:` rows, which share a scenario and thus share state:

```java
private String uniqueSuffix() {
    return "_" + UUID.randomUUID().toString().replace("-", "").substring(0, 8);
}
```

**✅ Preserve intentional invalid values.** `ComponentTestSteps` only appends
the suffix to *valid-length* usernames — otherwise `"ab"` would become
`"ab_a1b2c3d4"` and the validation test would silently pass for the wrong
reason. This is the subtlest good habit in the codebase.

**❌ Never order scenarios.** No scenario may depend on a previous one
having run — JBehave gives no such guarantee.

## Organizing the suite

**✅ Split stories by purpose, tag by concern.** This repo's layout:

| File | Purpose axis | Meta tags |
|---|---|---|
| `smoke_tests.story` | speed/criticality | `@smoke @high_priority` |
| `component_tests.story` | scope | `@component @validation` |
| `integration_tests.story` | boundaries | `@integration @external_api` |
| `regression_tests.story` | breadth | `@regression @comprehensive` |

Tags then let you run *subsets* (`@csv_test`) without new runners.

**✅ One runner per suite, one suite per profile.** Makes `-Psmoke`,
`-Dtest=SmokeStoryRunner`, and CI jobs all trivially consistent.

## Step definition hygiene

**✅ Keep steps thin.** A step translates language → service call → assertion.
Business logic belongs in `UserService`, not in step methods.

**✅ Reuse via delegation.** Several phrasings can share one method:

```java
@When("I register the user")
public void whenRegisterUser() {
    whenUserRegisters();        // delegate to the canonical phrasing
}
```

**✅ Register shared step classes in every runner** — generic vocabulary
(`I register the user`) then works across suites automatically.

**✅ Assert outcomes, not internals** — `assertTrue(result.contains(
"successfully"))` checks the contract, not the implementation.

## Keeping the suite fast & green

| Do | Don't |
|---|---|
| Keep smoke at ~5 scenarios | Let it accrete into a mini-regression |
| Stub unstable external calls (WireMock) | Depend on the public internet in every suite |
| Use `deleteAllUsersAndFlush` + unique data | Share rows between scenarios |
| Upload reports `if: always()` in CI | Lose the report when a suite fails |
| Add a regression scenario per bug fix | Let known bugs return silently |

## Anti-patterns to avoid

- **Gherkin-as-script** — `When I click the button with id "btn-42"` (couples
  spec to implementation; rewrites every refactor).
- **The endless `And` chain** — 15-step scenarios that test 15 things; split
  or use `Lifecycle:`/`Examples:` structure.
- **Assertion-free `Then`** — a `Then` that only logs is a test that always passes.
- **Sleep-based waits** — if async creeps in, use Awaitility (already on the
  classpath), never `Thread.sleep`.
- **Copy-paste steps** — if two step methods differ by one word, parameterize.

## The BDD golden rule

> If a change to the *implementation* forces a change to the *story text*,
> the story was written at the wrong level of abstraction. Stories should only
> change when the **business behavior** changes.
