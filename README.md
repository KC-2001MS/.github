# KC-2001MS/.github

Shared GitHub Actions workflows for KC-2001MS repositories.

Workflows in this repository do not run on their own and are not applied to
other repositories automatically. Each repository opts in by adding a small
caller workflow that points here with `uses:`.

| Workflow | Purpose | Docs |
| --- | --- | --- |
| `.github/workflows/swift-package-build.yml` | Build and test a Swift package on macOS, Linux and Windows | [docs/swift-ci.md](docs/swift-ci.md) |
| `.github/workflows/swift-format-lint.yml` | swift-format lint | [docs/swift-ci.md](docs/swift-ci.md) |
| `.github/workflows/swift-docc.yml` | DocC build and GitHub Pages deploy | [docs/swift-ci.md](docs/swift-ci.md) |
| `.github/workflows/ci-auto-fix.yml` | Have Claude Code open a fix PR when a workflow fails | Comment at the top of the file |

Caller example:

```yaml
jobs:
  build:
    uses: KC-2001MS/.github/.github/workflows/swift-package-build.yml@main
```

This repository must stay public, because public repositories cannot call
reusable workflows that live in a private repository.
