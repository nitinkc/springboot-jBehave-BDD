# Regression Testing

## Theory

**Regression testing** re-runs previously working functionality to detect
**regressions** — defects accidentally introduced by new changes. It answers:

> *"Did anything that used to work break?"*

Regression suites are the **safety net** that makes refactoring, dependency
upgrades, and feature work safe. Without them, every change is a gamble;
with them, the cost of change stays flat.

**Characteristics**

- **Cumulative** — every bug fix ideally adds a test that would have caught it.
- **Comprehensive** — covers the system end-to-end, including error paths.
- **Automated** — manual regression at scale is the classic path to QA
  bottlenecks and release fear.
- **Usually the longest-running suite** — run it on merges/nightly rather than
  on every save.

**Selection strategies** (when the full suite is too big)

| Strategy | How |
|---|---|
| Run everything | This repo — suite is still small enough |
| Test impact analysis | Only tests touching changed code |
| Risk-based selection | Highest-priority/business-critical areas first |
| Historical failure data | Tests that fail most often / most recently broke |

## In this repository

### The story — `regression_tests.story`

```gherkin
Meta:
@regression
@full_system
@comprehensive

Narrative:
As a QA engineer
I want to run comprehensive regression tests
So that system changes don't break existing functionality
```

8 scenarios covering the **entire system surface**:

| Scenario | What it guards against |
|---|---|
| End-to-end user lifecycle | Register → read → update → read → delete, all verified |
| Concurrent user registrations | Race conditions, unique-constraint handling under parallelism |
| External API integration | JSONPlaceholder enrichment end-to-end |
| Resilience when API is unavailable | Graceful degradation / fallback |
| Data validation across bulk ops | Consistent rules under load |
| API endpoint comprehensive testing | Every REST endpoint (GET/POST/PUT/DELETE/count/health) |
| Error handling and edge cases | 404s, 400s, DB errors, logging |
| **CSV file-based registration** | Data-driven bulk regression — see below |

### Highlight: full lifecycle in one scenario

```gherkin
Scenario: End-to-end user lifecycle management
Given the system is clean with no existing users
When I register a user with username "regression_user"
And I retrieve the user by username
And I update the user's email to "updated@test.com"
And I retrieve the user again
Then the user should have the updated email
And the user count should be 1
When I delete the user
Then the user should not be found
And the user count should be 0
```

Note this bends the *"one `When` per scenario"* guideline on purpose — a
**lifecycle** is itself one coherent behavior, and sequencing `When`s inside a
single scenario is the idiomatic way to express it.

### Highlight: concurrency

```gherkin
Scenario: Concurrent user registrations
Given I have multiple user registration requests:
|username|email|
|user1|user1@test.com|
|user2|user2@test.com|
|user3|user3@test.com|
When I register all users concurrently
Then all users should be registered successfully
And I should be able to retrieve all users
And the user count should be 3
```

`RegressionTestSteps.whenRegisterAllUsersConcurrently` dispatches the
registrations on parallel threads — catching the class of bugs (shared
state, constraint handling) that sequential tests *cannot* find.

### Highlight: CSV-driven regression

The last scenario reads request and expectation files from
`src/test/resources/testdata/`:

```gherkin
Scenario: File-based batch user registration testing
Meta:
@csv_test
@file_based
Given I load user registration test data from "testdata/user_registration_requests.csv"
And I load expected responses from "testdata/user_registration_expected_responses.csv"
When I execute all registration requests from the file
Then the results should match the expected responses
And I should have processed 5 records
```

```csv title="testdata/user_registration_requests.csv"
username,password,email,firstName,lastName,expectedResult
csvuser1,password123,csvuser1@test.com,John,Doe,success
csvuser3,pass,csvuser3@test.com,Invalid,Password,validation_error
x,password123,shortuser@test.com,Short,Username,validation_error
```

This is **keyword/data-driven testing**: adding a regression case is a CSV
edit — no code change required. See [Data-Driven Testing](../jbehave/data-driven.md#csv-driven-tests).

### The runner — `RegressionStoryRunner`

Loads all four step classes, including `RegressionTestSteps`, and targets
`regression_tests.story` only.

### Run it

```bash
./mvnw -Pregression test
./mvnw -Dtest=RegressionStoryRunner test
```

## Key takeaways

- Regression suites protect **past investment**: every bug that ever shipped
  (and got a test) stays dead.
- This suite deliberately mixes lifecycle, concurrency, resilience, REST-surface,
  and CSV-driven scenarios — breadth is the point.
- Keep it *fast enough to run* on every merge; a regression suite nobody runs
  is dead weight.
