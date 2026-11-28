# Testing Fundamentals

Before diving into BDD and JBehave, it helps to share a common vocabulary for
*what* testing is and *how* tests are classified.

## Why we test

- **Verification** — did we build the software right? (conformance to spec)
- **Validation** — did we build the right software? (fitness for purpose)
- **Risk reduction** — finding defects early is orders of magnitude cheaper
  than finding them in production.
- **Design feedback** — code that is hard to test is usually hard to maintain.
- **Regression safety net** — permission to refactor and evolve the codebase.

## The test pyramid

```mermaid
graph BT
    A["Unit tests<br/>(many, fast, cheap)"] --> B["Component / Service tests<br/>(fewer, medium speed)"]
    B --> C["Integration tests<br/>(slower, heavier setup)"]
    C --> D["End-to-End / UI tests<br/>(very few, slow, brittle)"]
```

| Layer | Scope | Speed | Cost per test | Failure diagnosis |
|---|---|---|---|---|
| Unit | One class/method, all collaborators mocked | ms | Low | Immediate — points at one method |
| Component | One module with real internals (real repo + H2) | 100ms–s | Medium | Points at a component |
| Integration | Two or more components wired together | s | Medium–high | Boundary between components |
| E2E / Acceptance | Full stack through the real interface | s–min | High | Can be anywhere |

The pyramid is a *heuristic*: most coverage should live at the bottom where
tests are fast and deterministic. This repo weights its coverage toward
**component** and **integration** tests written in BDD form, with a thin
E2E-style layer in the regression suite.

!!! tip "The test trophy / honeycomb"
    Modern guidance (especially for microservices) sometimes favors more
    *integration* tests over mocks-heavy unit tests — the shape matters less
    than the properties: fast feedback, trustworthy failures, reasonable cost.

## Classifying tests

### By level (scope)

`Unit → Component → Integration → System → Acceptance` — see the pyramid above.

### By purpose

- **Functional** — does the feature do what the spec says? (most of this repo)
- **Non-functional** — performance, security, usability, reliability
  (covered conceptually in [Other Test Types](../testing-types/other-types.md))

### By timing in the lifecycle

| Type | When | Question it answers |
|---|---|---|
| Smoke / Build-verification | Right after a deploy or build | "Is the app alive enough to test?" |
| Sanity | After a small, targeted change | "Does the changed area still behave?" |
| Regression | Before release / on every merge | "Did anything that used to work break?" |
| Acceptance | Before delivery to stakeholders | "Does this satisfy the business need?" |

### By technique

- **White-box** — tests know the internals (statement/branch coverage).
- **Black-box** — tests only see inputs/outputs (most BDD scenarios).
- **Grey-box** — tests use internal knowledge opportunistically (e.g., this
  repo seeds the DB directly, then asserts through the service layer).

## The Arrange–Act–Assert pattern

Nearly every automated test — JUnit or JBehave — follows AAA:

```java
// Arrange  (Given) — set up state
UserRegistrationDto dto = UserRegistrationDto.builder()
        .username("john_doe").password("password123")
        .email("john@example.com").build();

// Act      (When) — exercise the behavior
String result = userService.registerUser(dto);

// Assert   (Then) — verify the outcome
assertTrue(result.contains("successfully"));
```

This maps 1:1 onto BDD's `Given / When / Then` — that is not a coincidence;
BDD is AAA expressed in business language.

## Test doubles

When isolating a unit under test, real collaborators are replaced by *test doubles*
(Gerard Meszaros, *xUnit Test Patterns*):

| Double | What it does | Example use |
|---|---|---|
| **Dummy** | Passed around, never used | Filling a required constructor arg |
| **Stub** | Returns canned answers | `webClient` returning a fixed `ExternalUserDto` |
| **Spy** | Stub that records calls | Verify `userService.registerUser` was called once |
| **Mock** | Verifies expectations itself | Mockito `verify(...)` / `when(...)` |
| **Fake** | Working simplified impl | H2 standing in for Postgres — this repo's approach |

!!! note "Fakes vs. mocks in this repo"
    The repo prefers *fakes* (real H2 database, real Spring context) over heavy
    mocking. That trades a little speed for much higher confidence that the
    JPA mappings, transactions, and queries actually work.

## Properties of a good test — FIRST

- **F**ast — feedback in seconds, not minutes.
- **I**solated — no test depends on another test's leftovers
  (this repo calls `userService.deleteAllUsersAndFlush()` in `@BeforeScenario`).
- **R**epeatable — same result every time, in any environment.
- **S**elf-validating — binary pass/fail, no human inspection of logs.
- **T**imely — written alongside (or before, in TDD/BDD) the code.

## Coverage and its limits

- **Line/branch coverage** measures execution, not assertion quality.
- A suite that never asserts can reach 100% coverage and find zero bugs.
- **Mutation testing** (e.g., PIT for Java) addresses this by deliberately
  breaking the code and checking that a test fails.

## Common anti-patterns

- **Ice-cream cone** — lots of slow E2E tests, few unit tests.
- **Flaky tests** — shared state, real clocks, network dependencies, `Thread.sleep`.
- **The Liar** — a test that always passes (or whose assertions can't run).
- **Giant test** — one test that verifies twenty things; when it fails you
  learn nothing about *what* failed. BDD's one-scenario-one-behavior rule
  exists precisely to prevent this.
