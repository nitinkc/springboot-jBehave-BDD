# Running the Tests

## Command reference

| Command | What runs |
|---|---|
| `./mvnw test` | JUnit tests **and** all `*StoryRunner` suites (default Surefire includes) |
| `./mvnw -Dtest='*Test,*Tests,*TestCase' test` | Plain JUnit tests only (same as CI's `junit` job) |
| `./mvnw -Dtest=SmokeStoryRunner test` | Smoke suite only |
| `./mvnw -Dtest=ComponentStoryRunner test` | Component suite only |
| `./mvnw -Dtest=IntegrationStoryRunner test` | Integration suite only |
| `./mvnw -Dtest=RegressionStoryRunner test` | Regression suite only |
| `./mvnw -Dtest=UserRegistrationStoryRunner test` | User registration story only |
| `./mvnw -Psmoke test` | Smoke via profile (same effect as `-Dtest=SmokeStoryRunner`) |
| `./mvnw -Pcomponent test` | Component via profile |
| `./mvnw -Pregression test` | Regression via profile |
| `./mvnw -Pall-jbehave test` | **Every** JBehave suite |
| `./run-jbehave.sh` | Wrapper for `-Pall-jbehave test` + report paths |

!!! tip "`-Dtest` vs. profiles"
    `-Dtest=X` selects a class directly — quickest feedback loop for one suite.
    Profiles (`-Psmoke` etc.) exist mainly so CI/release tooling has stable,
    named entry points. Both work locally.

## A typical workflow

```bash
# 1. Fast gate while developing
./mvnw -Dtest=SmokeStoryRunner test

# 2. The suite you're working on
./mvnw -Dtest=ComponentStoryRunner test

# 3. Before pushing — everything
./run-jbehave.sh
```

## IntelliJ IDEA

Ready-made run configurations live in `.run/`:

- `Smoke.run.xml`
- `ComponentStoryRunner.run.xml`
- `UserRegistrationStoryRunner.run.xml`
- `Integration tests.run.xml`

Or right-click any `*StoryRunner.java` → **Run** — JBehave's `JUnitStories`
is a standard JUnit-4 test as far as the IDE is concerned.

## Where output lands

| Path | Contents |
|---|---|
| `target/jbehave/` | Raw JBehave output per story |
| `target/jbehave/view/` | HTML reports (open `index.html` in a browser) |
| `target/jbehave/*.txt` | Plain-text story results |
| `target/surefire-reports/` | Standard JUnit XML/txt — what CI parses |

## Useful debugging flags

```bash
# Verbose console output from step execution
./mvnw -Dtest=ComponentStoryRunner test | less

# See every SQL statement (enabled by TestConfig already)
# spring.jpa.show-sql=true is set in @TestPropertySource

# Dry-run: verify all steps resolve without executing
# (flip doDryRun in the runner's StoryControls)
```

`ComponentStoryRunner` additionally sets
`doSkipScenariosAfterFailure(false)` — scenarios keep running after a failure
so you see the whole picture in one run, rather than the suite stopping at the
first red scenario.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Stories silently skipped | Missing JUnit-4 provider — check `surefire-junit4` is still in `pom.xml` |
| `UnsupportedClassVersionError` | Forked JVM ≠ compiler JVM — the `<jvm>` Surefire setting fixes it |
| `IllegalAccessException` on Java 21 | Missing `--add-opens` argLine |
| "Story not found" | Story not on test classpath — `VerifyStoryResourceTest` exists to catch this |
| Data collision between examples | Forgot `uniqueSuffix()` — see [Data-Driven Testing](../jbehave/data-driven.md) |
