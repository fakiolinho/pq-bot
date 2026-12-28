# Marketplace listing copy

## Name

PQ Doctor Bot

## Short description

Post-quantum verdicts on pull requests and evidence-backed upgrade PRs from the signed Post-Quantum Index.

## Categories

- Security
- Continuous integration
- Code quality

## Pricing

Free and open source under MIT.

## Long description

PQ Doctor Bot checks Dockerfiles, Compose files, image lists, lockfiles and language manifests against the public [Post-Quantum Index](https://postquantumindex.org/). Every verdict comes from a measured run with a raw report, a signed receipt and a stable evidence URL.

Comment mode posts one sticky pull request comment showing the file and line, artifact and version, before and after verdicts, negotiated key exchange, and evidence links. It needs only `contents: read` and `pull-requests: write`.

Upgrade mode runs on a schedule or manually from the default branch. It opens a PR when a newer release in the same product line is measured PQ ready by default, or an issue titled `No PQ ready release in the 3.8.x line` (or `N.x` for depth 1) when only a different line is measured ready. Each product declares its `line_depth` in the index: 1 for major-only lines such as nginx 1.x, 2 for major.minor lines such as Python 3.8.x, Go 1.23.x, Alpine 3.21.x, Ruby 3.1.x, Erlang 27.x and PHP 8.4.x. It skips digest-pinned images, unmeasured versions, end-of-life targets, configuration-only ready lines and ambiguous variants. Databases and brokers never receive automatic major upgrade PRs. The bot never auto-merges.

Each upgrade PR includes the change type, the deciding component from the index, the before and after evidence, and a warning to read the upstream release notes before merging. The index measures key exchange only and has not tested the caller's application.

When using the default public index URL, the action verifies the signed Ed25519 and ML-DSA-65 snapshot before acting. The verifier needs OpenSSL 3.5 or newer.

## Example

```yaml
name: PQ Doctor Bot

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  pq-bot:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: fakiolinho/pq-bot@v0.63.0
        with:
          mode: comment
```

## Permissions

- Comment mode: `contents: read`, `pull-requests: write`
- Upgrade mode: `contents: write`, `pull-requests: write`, `issues: write`

## Links

- Source: https://github.com/fakiolinho/pq-bot
- Implementation: https://github.com/fakiolinho/pq-doctor/tree/main/pq-bot
- Index: https://postquantumindex.org/
- Data API: https://postquantumindex.org/data/v1/index.json
- Guide: https://postquantumindex.org/ (search for PQ Doctor Bot)

## Release notes for v0.63.0

Initial Marketplace-ready entry point for the pq-doctor bot action. Includes comment mode, scheduled upgrade mode, signed snapshot verification, EOL filtering, major-upgrade issues, variant matching and digest refusal.
