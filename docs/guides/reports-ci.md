# Reports & CI/CD

## JBehave reports

Every runner configures reporters via `StoryReporterBuilder`:

```java
.useStoryReporterBuilder(new StoryReporterBuilder()
        .withDefaultFormats()
        .withFormats(Format.CONSOLE, Format.TXT, Format.HTML))
```

| Format | Destination | Use |
|---|---|---|
| `CONSOLE` | stdout | Live feedback in terminal/CI logs |
| `TXT` | `target/jbehave/*.txt` | Grep-able, script-friendly |
| `HTML` | `target/jbehave/view/` | Human-browsable story results — the "living documentation" output |

An HTML report renders each story with scenario status, executed step text,
and example-row results — readable by non-developers, which is the whole
point of BDD output.

## The CI pipeline — `.github/workflows/ci.yml`

One job per suite, all in parallel:

```mermaid
graph TD
    PUSH[push/PR to main] --> J[junit: *Test classes]
    PUSH --> S[smoke: SmokeStoryRunner]
    PUSH --> C[component: ComponentStoryRunner]
    PUSH --> R[regression: RegressionStoryRunner]
    PUSH --> I[integration: IntegrationStoryRunner]
    S & C & R & I --> P["publish-docs<br/>mkdocs build + merge reports<br/>→ site/"]
    P --> D[deploy-pages<br/>GitHub Pages]
```

Each BDD job follows the same shape:

```yaml
smoke:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-java@v4
      with:
        distribution: "temurin"
        java-version: "21"
        cache: "maven"
    - run: chmod +x mvnw
    - name: Run smoke stories
      run: ./mvnw -B -Dtest=SmokeStoryRunner test
    - name: Upload smoke jBehave reports
      if: always()                          # reports even when tests fail
      uses: actions/upload-artifact@v4
      with:
        name: smoke-jbehave-reports
        path: target/jbehave/**
```

The `junit` job deliberately selects only classic test classes:

```bash
./mvnw -B -Dtest='*Test,*Tests,*TestCase' test
```

(`*StoryRunner` names don't match those globs.)

## Published site — one site for docs and reports

On `main` builds only, the `publish-docs` job produces a **single GitHub
Pages site** containing both this documentation and the JBehave reports:

```yaml
publish-docs:
  needs: [smoke, component, regression, integration]
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v5
      with:
        python-version: "3.12"
        cache: "pip"
        cache-dependency-path: docs/requirements.txt
    - run: pip install -r docs/requirements.txt
    - uses: actions/download-artifact@v4      # ← the four *-jbehave-reports artifacts
      with: { path: artifacts }
    - run: mkdocs build --clean               # docs/ → site/
    - run: |                                  # merge reports under /reports/
        for dir in artifacts/*-jbehave-reports; do
          suite=$(basename "$dir"); suite=${suite%-jbehave-reports}
          mkdir -p "site/reports/$suite"
          cp -R "$dir"/* "site/reports/$suite"/
        done
    - uses: actions/upload-pages-artifact@v3
      with: { path: site }
```

The resulting site layout:

```
site/                       # published to GitHub Pages
├── index.html              # this documentation site (Material theme)
├── reports/
│   ├── index.html          # the [Test Reports](../reports.md) page
│   ├── smoke/view/index.html
│   ├── component/view/index.html
│   ├── regression/view/index.html
│   └── integration/view/index.html
└── ...other doc pages
```

The [Test Reports](../reports.md) page links straight into each suite's
report — **the docs and the living test output are the same site**, no second
landing page to maintain. `deploy-pages` then publishes `site/` via
`actions/deploy-pages`.

## Why the design works

- **Parallel suite jobs** — wall-clock time is `max(suites)`, not `sum(suites)`.
- **Fail-fast signal, full report** — `if: always()` on artifact upload means
  a red suite still leaves its HTML report behind for diagnosis.
- **Suite-level granularity** — a flaky integration job doesn't hide a green
  component suite; reruns target one job.

## Possible evolutions

| Idea | Mechanism |
|---|---|
| Gate heavy suites on smoke | `needs: [smoke]` on component/integration/regression jobs |
| Filter by meta tags | `-Djbehave.meta.filter` or `metaFilter` in runner config — e.g., run only `@csv_test` scenarios |
| JUnit XML for dashboards | JBehave `JUnitXMLReport` or Surefire XML parsing by test-report actions |
| Nightly full matrix | `schedule:` trigger running `-Pall-jbehave` |
