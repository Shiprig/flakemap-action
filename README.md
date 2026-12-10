# Flakemap GitHub Action

Upload JUnit XML reports from **Vitest**, **Jest**, or **Playwright** via GitHub Actions OIDC (no API keys required for public repositories), score flakiness across commits, and post a single idempotent PR comment separating known-flaky tests from newly introduced failures.

## Usage

```yaml
permissions:
  contents: read
  pull-requests: write
  id-token: write

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pnpm test -- --reporter=junit --outputFile=junit.xml
        continue-on-error: true

      - name: Flakemap
        if: always()
        uses: shiprig/flakemap-action@v1
        with:
          report-path: "**/junit.xml"
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `report-path` | Yes | — | Glob pattern matching JUnit XML files |
| `api-url` | No | `https://flakemap-api.shiprig.workers.dev` | Flakemap ingest API base URL |
| `comment-on-pr` | No | `true` | Create or update an idempotent PR comment |
| `fail-on-error` | No | `false` | Fail the step if Flakemap upload fails |

## Fork PRs

On external fork pull requests, GitHub restricts `id-token: write` and `pull-requests: write`. Flakemap detects this automatically, parses your JUnit XML locally, writes a Markdown report to `$GITHUB_STEP_SUMMARY`, and exits `0` without requiring `pull_request_target`.

## Links

- Web playground & public dashboards: https://flakemap.shiprig.workers.dev
- Root-cause fix guides: https://flakemap.shiprig.workers.dev/fixes
- Local CLI: `npx flakemap`

## License

Proprietary. See [LICENSE.md](LICENSE.md). A Shiprig tool.
