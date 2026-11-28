# Other Test Types

Beyond the functional test levels this repo implements, these types complete
the testing landscape — with notes on where each would plug in here.

## Non-functional types

### Performance / load / stress / soak

| Variant | Question |
|---|---|
| Performance | Are response times within budget? |
| Load | Does it hold at *expected* concurrency? |
| Stress | Where does it *break* beyond expected load? |
| Soak / endurance | Does it degrade over hours (leaks, growth)? |
| Spike | Does it survive sudden traffic bursts? |

Tools: JMeter, Gatling, k6, Locust.

*Where it fits:* the `Concurrent user registrations` scenario in
`regression_tests.story` is a baby step — a real load test would wrap
`UserController` endpoints in k6/Gatling scenarios rather than JBehave stories.

### Security testing

SAST (SpotBugs/Checkstyle + Spotless, SonarQube), DAST (OWASP ZAP), dependency
scanning (`mvn dependency-check`, Snyk, GitHub Dependabot), plus authn/authz
and input-validation tests. The `malformed requests should return 400`
assertions in the regression story are functional precursors.

### Reliability / resilience / chaos

How the system behaves when dependencies fail. This repo already has one:

```gherkin
Scenario: System resilience with external API unavailable
Given the external API is unavailable
When I register a user with external user ID "999"
Then the user should be registered without external data
And a fallback message should be returned
```

Tooling for the real thing: WireMock fault injection, Toxiproxy, Chaos Monkey.

## Structural / contract types

### Contract testing

Verifies that provider and consumer agree on an API contract **without running
both systems**. Tools: **Pact**, Spring Cloud Contract.

*Where it fits:* `ExternalUserService` consumes JSONPlaceholder — a consumer
contract test would record expected request/response pairs so upstream changes
get caught without a live call. The **WireMock** dependency already in
`pom.xml` is the lighter-weight version: stub the API in-process instead of
hitting the internet.

```java
// What a WireMock-backed test would look like
wireMock.stubFor(get("/users/2")
        .willReturn(okJson("""
            {"id":2,"username":"Antonette","email":"x@y.z"}""")));
```

### Schema / API testing

Validating that responses conform to the OpenAPI document. Conveniently, this
repo already generates one via **springdoc-openapi** (`/api-docs`,
`/swagger-ui.html`) — a schema-validation step could assert responses against it.

## Quality-of-suite types

### Mutation testing

Deliberately mutates the code (`x > 0` → `x >= 0`) and checks a test fails —
measures your suite's *actual* fault-detection power rather than coverage.
Java tool: **PIT** (`org.pitest:pitest-maven`).

### Property-based testing

Instead of hand-picked examples, generate hundreds of inputs and assert
**invariants** ("registration never throws NPE", "stored user always equals
submitted user"). JVM tool: **jqwik**. It generalizes what `Examples:` tables
do with a handful of rows.

## Process types

### Exploratory testing

Humans probing the app guided by charters — finds the bugs scripted tests
never imagined. Complements, never replaces, automation.

### Alpha / beta / canary

Releasing to limited user populations before full rollout — production
"tests" on real usage. Canary deploys + feature flags are the
deployment-pipeline equivalent.

### Accessibility & usability

WCAG compliance, screen-reader checks — irrelevant for this API-only repo,
essential for anything with a UI.

## Where this repo's toolbox stands

| Capability | Status |
|---|---|
| Functional BDD (smoke/component/integration/regression) | ✅ Implemented |
| Classic JUnit smoke (`contextLoads`) | ✅ Implemented |
| HTTP stubbing (**WireMock**) | 📦 On classpath, unused — ready for contract/resilience tests |
| Real containers (**Testcontainers**) | 📦 On classpath — ready for real-DB integration tests |
| Async assertion (**Awaitility**) | 📦 On classpath — ready for event-driven/polling tests |
| Mutation / property-based / load | ❌ Would need new dependencies |

## Key takeaway

The pyramid handles *functional correctness*; production-readiness needs the
**non-functional** ring around it — performance, security, resilience, and
contract stability. This repo's dependency choices already anticipate that
next step.
