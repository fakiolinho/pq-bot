# PQ Doctor Bot

A GitHub Action that comments on pull requests with measured post-quantum verdicts from the [Post-Quantum Index](https://postquantumindex.org/) and, when explicitly enabled, opens evidence-backed upgrade PRs.

The bot reads the signed index data, not version numbers alone. It never auto-merges and never rewrites image digests.

## Comment mode

Comment mode only needs `contents: read` and `pull-requests: write`:

```yaml
name: PQ Doctor Bot

on:
  pull_request:
    paths:
      - "**/Dockerfile*"
      - "**/compose*.yml"
      - "**/compose*.yaml"
      - "**/package.json"
      - "**/package-lock.json"
      - "**/requirements*.txt"
      - "**/pyproject.toml"
      - "**/go.mod"
      - "**/Cargo.lock"
      - "**/composer.json"
      - "**/composer.lock"
      - "**/Gemfile"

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

The workflow posts one sticky comment per pull request with the file and line, artifact and version, before and after verdicts, key exchange, index evidence, and signed receipt links.

## Upgrade mode

Upgrade mode runs on a schedule or manually from the default branch. It needs `contents: write` to push `pq-bot/<product>` branches, `pull-requests: write` to open or update PRs, and `issues: write` to open the no-same-line-ready issues:

```yaml
name: PQ Doctor Bot upgrades

on:
  schedule:
    - cron: "0 6 * * 1"
  workflow_dispatch:

permissions:
  contents: write
  issues: write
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
          mode: upgrade
```

Upgrade mode updates Dockerfile and Compose image tags plus supported manifest constraints where the version constraint is safe to change. It skips digest-pinned lines, unmeasured versions, `PQ ready after configuration` lines, end-of-life targets from the index EOL data, and ambiguous or mismatched image variants.

It chooses the lowest ready supported target above the current version. Each product declares its `line_depth` in the index (1 for major-only lines such as nginx 1.x, 2 for major.minor lines such as Python 3.8.x, Go 1.23.x, Alpine 3.21.x, Ruby 3.1.x, Erlang 27.x and PHP 8.4.x). If only a different line is ready, it opens an issue titled `No PQ ready release in the 3.8.x line` (or `N.x` for depth 1) instead of a PR. Databases and brokers never receive automatic major upgrade PRs.

For upgrade mode to open pull requests with the workflow `GITHUB_TOKEN`, enable **Settings → Actions → General → Workflow permissions → Allow GitHub Actions to create and approve pull requests** in the caller repository. Without it the bot can push the branch and open issues, but `gh pr create` is refused. Alternatively pass a GitHub App token.

Each PR includes the change type, deciding component from the index, the before and after evidence, and this warning:

> Read the upstream release notes before merging. The index measures key exchange only and has not tested your application against this version.

## Configuration

Create `.github/pq.yml`:

```yaml
version: 1

comment:
  enabled: true
  fail-on: never        # never | not-ready | regression
  update-sticky: true

upgrade:
  enabled: false
  labels: [pq-upgrade]
  one-pr-per: product
  ignore: []
  max-prs: 3
  paths:
    - Dockerfile
    - compose.yaml
    - requirements.txt
    - go.mod
    - Cargo.lock
```

- `comment.fail-on: never` reports only. `not-ready` fails when a changed artifact is measured Not PQ ready. `regression` fails when a change moves an artifact to a worse measured state.
- `upgrade.enabled` defaults to `false`; set it to `true` for upgrade mode to open PRs or issues.
- `upgrade.paths` limits which files upgrade mode reads. When empty, tracked supported files are scanned.
- `upgrade.ignore` lists product ids to skip.
- `upgrade.max-prs` caps upgrade PRs per run; default 3.

## Safety and limits

- When `index-source` is the default public URL, the bot verifies the signed index snapshot before acting and refuses to run if verification fails. The verifier needs OpenSSL 3.5 or newer.
- Comment mode is read-only apart from one PR comment.
- Upgrade mode opens pull requests and issues; it never pushes to the default branch and never merges.
- Only measured verdicts are used. Unmeasured versions are reported as `Not in index`.
- Third-party image rebuilds are not matched to official measured images.
- Digest-pinned images are skipped by upgrade mode until digest resolution is implemented.
- Image tags must match a measured variant exactly, with `slim` mapped to `debian-slim` and `jdk` to `temurin-jdk`. Untagged images match a `debian` or `default` variant, or the only measured variant; ambiguous tags are skipped.
- Exact lockfile versions that require a registry patch lookup are reported in comments but skipped for automatic PRs.

## How this repository is organized

The action implementation lives in [`fakiolinho/pq-doctor/pq-bot`](https://github.com/fakiolinho/pq-doctor/tree/main/pq-bot). This repository is the Marketplace-ready entry point and pins the implementation to a release tag.

The public index data is at [postquantumindex.org/data/v1/index.json](https://postquantumindex.org/data/v1/index.json). The full guide is at [postquantumindex.org](https://postquantumindex.org/).

## License

MIT. See [LICENSE](LICENSE).
