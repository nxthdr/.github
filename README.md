# nxthdr/.github

Shared CI workflows and Renovate preset of the nxthdr organization. A fix made here
applies to every repository at once.

## Reusable workflows

| Workflow | What it does |
|---|---|
| [`rust.yml`](.github/workflows/rust.yml) | `cargo fmt --check`, `clippy -D warnings`, `test` (and optionally `doc`), one job with the Rust cache. |
| [`image.yml`](.github/workflows/image.yml) | Container image `ghcr.io/nxthdr/<repo>`. On `main` and tags: amd64 + arm64 on native runners with the layer cache, published as `:main` / `:<version>`, then the other images are deleted. Elsewhere (PRs, Renovate branches): amd64 build only, not published. |
| [`crate.yml`](.github/workflows/crate.yml) | crates.io release on a `vX.Y.Z` tag: checks the tag against the versions, publishes the workspace with Trusted Publishing (no stored token), creates the GitHub Release. |
| [`claude.yml`](.github/workflows/claude.yml) | Claude Code on `@claude` mentions. |
| [`claude-review.yml`](.github/workflows/claude-review.yml) | Claude review when a PR is opened (advisory). |

The usual CI of a Rust service:

```yaml
name: CICD

on:
  push:
    branches: [ main, "renovate/**" ]
    tags: [ "*" ]
  pull_request:
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}

permissions:
  contents: read
  packages: write

jobs:
  rust:
    uses: nxthdr/.github/.github/workflows/rust.yml@main
    with:
      apt-packages: libpcap-dev capnproto

  image:
    needs: rust
    uses: nxthdr/.github/.github/workflows/image.yml@main
```

Conventions:

- **Triggers:** pushes to `main` (publishes), to `renovate/**` (Renovate merges minor
  updates straight from the branch once its checks pass: the checks must run there),
  tags, and pull requests. Other branch pushes run through their pull request only,
  so nothing runs twice.
- **Images:** only `:main` and versions are published; the infrastructure deploys `:main`.
  Pull requests and branches only check that the image builds.
- **Cleanup:** after each `main` build, every image other than `:main` and versions is
  deleted ([ghcr-cleanup-action](https://github.com/dataaxiom/ghcr-cleanup-action), which
  keeps the platform images of multi-arch images). It runs on push, not on a schedule:
  GitHub disables scheduled workflows after 60 days without commits.
- **Rust toolchain:** pinned per repository in `rust-toolchain.toml` (`channel = "1.100"`:
  patch releases apply, minor ones come as a Renovate update), used by CI, the image
  build and local `cargo`. A new Rust release then cannot fail `fmt` or `clippy` on an
  unrelated pull request: its Renovate branch merges once the checks pass, or stays as a
  pull request to fix.
- **Generated code** (e.g. Cap'n Proto) is excluded from `cargo fmt` with
  `#[rustfmt::skip]` on its `mod` declaration.

The workflows are referenced at `@main`: a change here reaches every repository on its
next run. Check it on one repository (a pull request pointing at a branch of this
repository) before merging.

## Crate releases

Every crate is released the same way: a version tag, and CI publishes it.

1. `cargo release X.Y.Z --execute` ([cargo-release](https://github.com/crate-ci/cargo-release),
   configured by the repository's `release.toml` with `publish = false`): bumps the version
   (all the packages of a workspace), commits `chore: Release`, tags `vX.Y.Z` and pushes
   `main` and the tag. `main` requires pull requests, but org admins bypass the ruleset,
   so the release commit lands on `main` directly. Without `--execute` it is a dry run.
2. The tag's CI runs the checks, then [`crate.yml`](.github/workflows/crate.yml): it fails
   if a publishable package is not at the tag's version, publishes every package in
   dependency order (`cargo publish --workspace`), and creates the GitHub Release with
   generated notes. Services also publish their `:X.Y.Z` image from the same tag.

`release.toml`:

```toml
# cargo release X.Y.Z --execute: bumps the version, commits, tags vX.Y.Z and pushes.
# The tag's CI publishes to crates.io and creates the GitHub Release (nxthdr/.github crate.yml).
publish = false
tag-name = "v{{version}}"
# for a workspace, also:
# shared-version = true
# consolidate-commits = true
```

The CI job (the workflow must run on `v*` tags):

```yaml
  crate:
    needs: rust
    if: startsWith(github.ref, 'refs/tags/v')
    permissions:
      contents: write   # GitHub Release
      id-token: write   # crates.io Trusted Publishing
    uses: nxthdr/.github/.github/workflows/crate.yml@main
    with:
      apt-packages: libpcap-dev capnproto
```

Each crate has a **trusted publisher** on crates.io (crate → Settings → Trusted Publishing →
GitHub): owner `nxthdr`, the repository, and the repository's own workflow file (`cicd.yml`
or `ci.yml`), not `crate.yml`: crates.io checks the `workflow_ref` claim, which names the
calling workflow. Nobody keeps a crates.io token.

Gotchas:

- crates.io is publish-once: a version can be yanked, never replaced. If a publish fails
  half-way through a workspace, fix the cause and publish the remaining packages from a
  new patch version.
- `cargo publish` verifies that the build does not modify the source directory: build
  scripts (e.g. `capnpc`) write to `OUT_DIR`, included with
  `include!(concat!(env!("OUT_DIR"), "/x_capnp.rs"))`.

## Renovate preset

[`default.json`](default.json): `config:recommended`, weekly lock file maintenance,
security alerts, minor/patch/digest updates merged from their branch once the checks
pass, major GitHub Actions updates merged from their PR. In a repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>nxthdr/.github"]
}
```

with the repository's own rules after it (version ceilings, groups).
