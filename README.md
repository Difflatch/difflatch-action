# DiffLatch GitHub Action (`Orellius/difflatch-action`)

Thin public wrapper for the DiffLatch PR gate. Downloads a prebuilt, SHA-256 verified binary from GitHub Releases and runs offline with an Ed25519-signed license key (`DIFFLATCH_LICENSE_KEY`).

## Usage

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

      - uses: Orellius/difflatch-action@v0.2.0
        with:
          license-key: ${{ secrets.DIFFLATCH_LICENSE_KEY }}
          fail-on: high
          comment-pr: "true"
          upload-sarif: "true"
```

## Supported Runners

- `ubuntu-latest` / `ubuntu-22.04` (`x86_64-unknown-linux-gnu`)
- `macos-14` / Apple Silicon (`aarch64-apple-darwin`)
