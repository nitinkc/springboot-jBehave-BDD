# Test Reports

Every `main` build publishes this documentation site **with the latest JBehave
HTML reports merged into it** — one site, docs and living test output together.

## Latest suite reports

<div class="grid cards" markdown>

- :material-bell-check: **Smoke**

    Critical-path health check — 5 scenarios.

    <a href="smoke/view/index.html">Open report →</a>

- :material-cog-box: **Component**

    Per-module contracts and validation `Examples` matrices.

    <a href="component/view/index.html">Open report →</a>

- :material-link-variant: **Integration**

    Database, WebClient, Spring context, and transaction boundaries.

    <a href="integration/view/index.html">Open report →</a>

- :material-history: **Regression**

    Lifecycle, concurrency, REST surface, and CSV-driven scenarios.

    <a href="regression/view/index.html">Open report →</a>

</div>

!!! note "Where do these links point?"
    The `publish-docs` CI job builds this site, then copies each suite's
    `target/jbehave/**` artifact under `reports/<suite>/`. On the published
    site, the links above resolve to
    `<site>/reports/<suite>/view/index.html`.

    **Running locally?** These links won't exist inside `mkdocs serve` unless
    you run a suite first and copy `target/jbehave/` — just open
    `target/jbehave/view/index.html` directly instead.

## How the merge works

```mermaid
graph LR
    subgraph CI["publish-docs job (main only)"]
        D[docs/] -->|mkdocs build| S[site/]
        A["artifacts/<suite>-jbehave-reports"] -->|cp to site/reports/&lt;suite&gt;/| S
        S -->|upload-pages-artifact| P[(GitHub Pages)]
    end
```

The JBehave artifacts uploaded by each suite job contain the contents of
`target/jbehave/` — `view/index.html`, `.txt` story results, etc. — which is
why each report lands at `reports/<suite>/view/index.html`.

## Reading a JBehave report

Each HTML report shows, per story:

- **Scenario status** — green/red per scenario and per `Examples:` row
- **Executed steps** — the exact `Given/When/Then` text that ran
- **Failures** — assertion messages with expected vs. actual
- **Meta** — the tags (`@smoke`, `@csv_test`) on story and scenario

Because the steps read like plain English, these reports double as
**living documentation**: stakeholders can verify *what the system does* and
*that it works* in the same page.
