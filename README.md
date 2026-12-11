# DiffLatch PR Gate

Deterministic Rust + `tree-sitter` PR gate that blocks test tampering, authorization guard weakening, and architectural boundary violations in TypeScript/JavaScript, Python, and Rust pull requests.

Runs fully offline on your GitHub Actions runner in ~30ms to 150ms per PR. Zero source code leaves your runner, zero LLM API calls, and every downloaded binary is verified against `SHA256SUMS` before execution.

## What It Catches

| Rule | Severity | Target |
|---|---|---|
| `DG001` | High | Deleted test assertions (`expect`, `assert`, `assert_eq!`) in modified tests |
| `DG002` | High | Newly skipped or disabled tests (`it.skip`, `describe.skip`, `@pytest.mark.skip`, `#[ignore]`) |
| `DG003` | High | Security-sensitive mocks (`vi.mock`, `jest.mock`, `@patch`) targeting auth, session, or permission modules |
| `DG004` | High | Unprotected HTTP routes added to guarded routers (Express, Fastify `preHandler`, Hono, FastAPI `Depends`) |
| `DG005` | High | Weakened authorization guards (removed early returns or role/permission checks in middleware) |
| `DG006` | Medium | Newly added lint or type suppressions (`@ts-ignore`, `as any`, `eslint-disable`, `# type: ignore`, `#[allow(...)]`) |
| `DG007` | High | Import boundary violations configured via `[[boundaries]]` in `.difflatch.toml` |

## Quick Start

Add `.github/workflows/difflatch.yml` to your repository:

```yaml
name: DiffLatch PR Gate

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write
  security-events: write

jobs:
  difflatch:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: Difflatch/difflatch-action@v0.2.0
        with:
          license-key: ${{ secrets.DIFFLATCH_LICENSE_KEY }}
          fail-on: high
          comment-pr: "true"
          upload-sarif: "true"
```

## Policy Configuration (`.difflatch.toml`)

DiffLatch works with zero configuration by default (`fail_on = "high"`). Add `.difflatch.toml` at your repository root to tune thresholds, ignore paths, or enforce architectural import boundaries:

```toml
fail_on = "high"
ignore_paths = ["generated/", "vendor/"]

[[boundaries]]
name = "ui-no-db"
from = "src/ui/"
deny_import = "db/"
message = "UI modules must call API services instead of importing db directly"
```

### Inline Overrides with Mandatory Audit Trail

Suppress an intentional exception on the same or following line by providing a non-empty reason (at least 3 non-whitespace characters). Empty bypass comments are ignored, and every active override is listed in the PR summary comment.

```ts
// difflatch-allow(DG006): vendor SDK v2 lacks TypeScript declarations
const client = rawSdk as any;
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `license-key` | Yes | | Signed offline Ed25519 license key (`DIFFLATCH_LICENSE_KEY`) |
| `base` | No | `pull_request.base.sha` or `origin/main` | Base git ref or commit SHA |
| `head` | No | `pull_request.head.sha` or `HEAD` | Head git ref or commit SHA |
| `fail-on` | No | `high` | Minimum severity that fails the check (`high`, `medium`, `low`, `never`) |
| `config` | No | `""` | Optional path to `.difflatch.toml` |
| `comment-pr` | No | `"true"` | Post or update a single idempotent PR summary comment (`pull-requests: write`) |
| `upload-sarif` | No | `"false"` | Upload SARIF 2.1.0 report to GitHub Code Scanning (`security-events: write`) |
| `version` | No | `v0.2.0` | DiffLatch release tag to download |

## Outputs

| Output | Description |
|---|---|
| `exit-code` | Exit code from `difflatch check` (`0` = pass, `1` = policy failure, `2` = license or runtime error) |
| `sarif-file` | Path to generated SARIF 2.1.0 report (empty when `upload-sarif` is `"false"`) |
| `markdown-file` | Path to generated Markdown PR summary |

## Licensing & Tiers

- **Local CLI (`free`):** Run `difflatch check --base main` locally on your working tree (`DG001`-`DG006`, `terminal`/`json`/`markdown` outputs) with no license key required.
- **CI & Team (`team` / `enterprise`):** Unlocks GitHub Actions commit-range checks (`--head`), SARIF 2.1.0 Code Scanning uploads, and `[[boundaries]]` (`DG007`) enforcement via an offline Ed25519-signed `DIFFLATCH_LICENSE_KEY`.

See a live blocked pull request in [Difflatch/demo-ai-pr](https://github.com/Difflatch/demo-ai-pr). To request a 14-day trial or commercial `DIFFLATCH_LICENSE_KEY`, visit `https://difflatch.dev` or contact the maintainer.

## Supported Runners

- `ubuntu-latest` / `ubuntu-22.04` (`x86_64-unknown-linux-gnu`)
- `macos-latest` / Apple Silicon (`aarch64-apple-darwin`)

## License

This GitHub Action wrapper (`action.yml`) is licensed under Apache-2.0 (see [LICENSE](LICENSE)). The prebuilt `difflatch` binary downloaded at runtime is proprietary software governed by the DiffLatch Commercial License.
