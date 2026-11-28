# Behavior-Driven Development (BDD)

BDD is an agile software practice that encourages collaboration between
**developers, QA, and business stakeholders** to produce a shared,
unambiguous understanding of how software should behave — and then turns that
understanding into **executable specifications**.

## Origins

- Coined by **Dan North** (~2003–2006) as a response to problems with TDD:
  developers misunderstood "test", stakeholders couldn't read the tests, and
  teams tested the *code* rather than the *behavior*.
- Dan North reframed "test" as **behavior** and introduced the
  `Given / When / Then` template so specifications could be read by anyone.
- Liz Keogh, Chris Matts, and others extended it into **Example Mapping** and
  the idea of a *ubiquitous language* (borrowed from Domain-Driven Design).

## TDD vs. BDD vs. ATDD

| | TDD | BDD | ATDD |
|---|---|---|---|
| Focus | Unit-level design | System behavior | Acceptance criteria |
| Audience | Developers | Dev + QA + business | Business + dev + QA |
| Artifact | Unit tests | Executable stories (`.story` / `.feature`) | Acceptance tests per story |
| Driver | Red–green–refactor | Conversation → examples → automation | Define "done" before building |

BDD is often described as *"TDD done right, with the business in the room."*

## The core grammar

Every scenario follows the same template:

```gherkin
Scenario: User registration with minimal valid data
Given I have a new user with username "smoke_user" and email "smoke@test.com"
When I register the user
Then the registration should be successful
And the user should be stored in the database
```

*(Actual scenario from `smoke_tests.story` in this repo.)*

| Keyword | Maps to | Purpose |
|---|---|---|
| `Given` | **Arrange** | Establish context/preconditions. Past tense. |
| `When` | **Act** | The single action under test. Present tense. |
| `Then` | **Assert** | Observable outcome — what a *user* would notice. |
| `And` / `But` | — | Continues the previous keyword. |

**Rules of thumb**

- Exactly **one** `When` per scenario — you're testing *one* behavior.
- `Then` should assert *outcomes*, not implementation details.
- `Given` may do real setup (insert DB rows) — it's the "grey box" escape hatch.

## The Three Amigos

Before a story is coded, three perspectives meet and write examples together:

- **Business/Product** — what value does this deliver?
- **Development** — how will it be built? what's technically risky?
- **Testing/QA** — what could go wrong? what edge cases exist?

The output is a set of concrete **examples** that later become scenarios.
This repo's stories (e.g., the validation examples for username/email/password
in `component_tests.story`) read like the result of exactly that conversation.

## From conversation to code: the BDD cycle

```mermaid
graph LR
    A["Business goal<br/>(Feature)"] --> B["Three Amigos workshop<br/>(Examples)"]
    B --> C["Structured scenarios<br/>(.story files)"]
    C --> D["Automate steps<br/>(Step classes)"]
    D --> E["Outer loop fails"]
    E --> F["TDD inner loop<br/>to make it pass"]
    F --> G["Living documentation<br/>(reports)"]
    G --> B
```

1. **Outer loop** — write a failing BDD scenario describing the behavior.
2. **Inner loop** — use classic TDD on the units needed to make the scenario pass.
3. **Living documentation** — the stories themselves + the generated reports
   (`target/jbehave/view/`) *are* the documentation, always in sync with code.

## JBehave vs. Cucumber

| | JBehave (this repo) | Cucumber |
|---|---|---|
| Language | Java (one of the first BDD frameworks) | Polyglot (Java, JS, Ruby…), JVM via Cucumber-JVM |
| Grammar | `.story` files, `Meta:`/`Narrative:` headers | `.feature` files, Gherkin `Feature:`/`Background:`/`Rule:` |
| Parameter style | `$param` placeholders | `"{string}"`, `"{int}"` capture groups |
| Runner | `JUnitStories` / `JUnitStory` classes | `@Cucumber` JUnit-Platform suite |
| Data-driven | `Examples:` tables + `ExamplesTable` objects | `Examples:` / `Scenario Outline:` |
| Reporting | Built-in HTML/TXT/CONSOLE reporters | Extensive plugin ecosystem |

Both implement the same BDD ideas — the concepts on this site transfer 1:1.

## Benefits and honest limitations

**Benefits**

- Shared language kills *"that's not what I meant"* bugs — arguably the
  most expensive bug class.
- Scenarios double as **acceptance criteria** and **regression tests**.
- Reports are readable by non-developers.

**Limitations**

- Poorly written Gherkin (UI clicks, CSS selectors) is *worse* than a plain
  unit test — keep scenarios declarative.
- Step-definition maintenance is real work; reuse and a clean step library pay off.
- BDD adds value through *conversation* — automating stories nobody
  discussed buys the cost without the benefit.

## Living documentation

When `.story` files are version-controlled, executed in CI, and rendered as
HTML reports (this repo publishes them to GitHub Pages on every `main` build),
they become **living documentation**: a spec that can never silently drift
from the implementation, because drift makes the build red.
