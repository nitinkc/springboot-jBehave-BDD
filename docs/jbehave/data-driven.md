# Data-Driven Testing with JBehave

Data-driven testing separates **test logic** from **test data**: one scenario
template executes many input combinations. This repo uses all three JBehave
flavors — `Examples:` tables, in-step `ExamplesTable` arguments, and external
CSV files.

## 1. `Examples:` — scenario parametrization

The scenario runs **once per row**, with `<name>` placeholders substituted:

```gherkin
Scenario: User registration validation for password
Given I have a user registration request with password "<password>"
When I register the user
Then the registration should <result>

Examples:
|password|result|
|short|fail with validation error|
|validpassword123|be successful|
||fail with validation error|
```

Three executions: `short → fail`, `validpassword123 → pass`, and an **empty
cell → fail** (the repo's DTO validation treats empty as invalid).

Step side:

```java
@Given("I have a user registration request with password \"$password\"")
public void givenUserWithPassword(String password) {
    testUser = UserRegistrationDto.builder()
            .username("validuser" + uniqueSuffix())   // unique, so rows don't collide
            .password(password)
            .email(uniqueEmail())
            .build();
}

@Then("the registration should $result")
public void thenRegistrationShould(String result) { ... }
```

!!! warning "Isolation across example rows"
    Each row is an independent execution sharing the same H2 database. The
    `uniqueSuffix()`/`uniqueEmail()` helpers exist precisely so that a
    `password123` row can't collide with an earlier `valid_user` row on the
    unique constraints. `@BeforeScenario` does *not* run between rows of the
    same scenario — only between scenarios.

## 2. `ExamplesTable` as a step argument

A table placed **inline after a step line** is injected as an `ExamplesTable`
object — good for structured multi-field input in a single step:

```gherkin
Given I have a complete user registration request:
|username|password|email|firstName|lastName|phoneNumber|
|john_doe|password123|john@example.com|John|Doe|+1234567890|
```

```java
@Given("I have a complete user registration request: $userTable")
public void givenCompleteUserRegistration(ExamplesTable userTable) {
    Map<String, String> userData = userTable.getRows().getFirst();
    testUser = UserRegistrationDto.builder()
            .username(userData.get("username") + uniqueSuffix())
            .password(userData.get("password"))
            .email(userData.get("email"))
            .firstName(userData.get("firstName"))
            .lastName(userData.get("lastName"))
            .phoneNumber(userData.get("phoneNumber"))
            .build();
}
```

**Choosing between the two**

| Use `Examples:` | Use `ExamplesTable` step arg |
|---|---|
| N executions of the same template | 1 execution over a structured object |
| Boundary/validation matrices | Seeding multiple entities in a `Given` |
| Results differ per row | Table *is* the test fixture |

The regression suite uses the table-arg form for its concurrency scenario:

```gherkin
Given I have multiple user registration requests:
|username|email|
|user1|user1@test.com|
|user2|user2@test.com|
|user3|user3@test.com|
```

## 3. CSV-driven tests {#csv-driven-tests}

For large datasets, the regression story externalizes data entirely:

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

Two files pair **inputs** with **oracle**:

```csv title="user_registration_requests.csv"
username,password,email,firstName,lastName,expectedResult
csvuser1,password123,csvuser1@test.com,John,Doe,success
csvuser3,pass,csvuser3@test.com,Invalid,Password,validation_error
```

```csv title="user_registration_expected_responses.csv"
username,expectedStatus,expectedMessage
csvuser1,SUCCESS,User registered successfully
csvuser3,VALIDATION_ERROR,Password must be at least 8 characters
```

The step implementation in `RegressionTestSteps` reads the classpath CSVs into
`List<Map<String,String>>`, executes every request (adding `_csv_` unique
suffixes to avoid collisions), records each outcome's status in a map, and then
asserts the actual statuses match the expected file row-for-row:

```java
@When("I execute all registration requests from the file")
public void executeCsvRequests() {
    for (Map<String, String> requestData : csvRequestData) {
        String uniqueSuffix = "_csv_" + UUID.randomUUID().toString().substring(0, 8);
        // ... build DTO, register, classify result as SUCCESS / VALIDATION_ERROR
        csvTestResults.put(username, status);
    }
}

@Then("the results should match the expected responses")
public void resultsMatchExpected() {
    for (Map<String, String> expected : csvExpectedResponses) {
        String actualStatus = csvTestResults.get(expected.get("username"));
        assertEquals(expected.get("expectedStatus"), actualStatus);
    }
}
```

**Why this pattern is powerful**

- **QA owns the data** — adding a regression case is a CSV row, not a commit
  to Java code or even the `.story`.
- **Pairwise oracles** — expectations live in a separate file, so expected
  messages can be updated independently of inputs.
- **Count assertion** (`processed 5 records`) guards against silently skipped
  rows.

## Techniques summary

| Technique | Where in repo | Data lives in | Cases added by editing |
|---|---|---|---|
| `Examples:` table | `component_tests.story` | the `.story` | the `.story` |
| `ExamplesTable` step arg | `component_tests.story`, `regression_tests.story` | the `.story` | the `.story` |
| CSV files | `regression_tests.story` | `src/test/resources/testdata/` | CSV only |

## Key takeaways

- Prefer `Examples:` for **validation matrices**; prefer `ExamplesTable` args
  for **fixture setup**; prefer CSV for **bulk/paired-oracle datasets**.
- Always make generated data unique (`uniqueSuffix()`) or clean the DB —
  example rows share state within a scenario.
- Keep the count assertion: *"processed N records"* catches silent skips.
