# laudro/ci

The one source of truth for the GitHub Actions workflows of the `laudro` repos.
Fix a workflow here once, and every repo that calls it gets the fix on its next run.

## Workflows

| Workflow | What it does | Calling job needs |
|---|---|---|
| `docker-image.yml` | Builds one image and pushes `sha-<7 chars>` and `main` to ghcr.io, with the layer cache on. Output `tag`. | `contents: read`, `packages: write` |
| `bump-tag.yml` | Writes `sha-<7 chars>` into `deploy/k8s/kustomization.yaml` on main, so Argo CD deploys it. Never goes backwards. | `contents: write` |
| `release-tag.yml` | The newest `CHANGELOG.md` version becomes git tag `vX.Y.Z` and image tag `X.Y.Z`. Never moves a tag. | `contents: write`, `packages: write` |
| `pnpm-check.yml` | Installs a pnpm package from the lockfile, runs the given scripts in order, optional extra commands and an npm publish dry run. | `contents: read` |
| `github-release.yml` | Tag `v<version>` from `package.json` and a GitHub release with the CHANGELOG notes, optionally with a `git archive` asset. | `contents: write` |

Every workflow runs on the Avrea runners (`avrea-ubuntu-latest-2-vcpu`) unless the caller sets `runs-on`.
Actions inside are pinned to commit SHAs.

## Use

A repo that builds an image and deploys it with Argo CD (see `laudro/laudro-landing`, `.github/workflows/image.yml`):

```yaml
jobs:
  test:
    # the repo's own tests
  image:
    needs: test
    if: github.event_name != 'pull_request'
    uses: laudro/ci/.github/workflows/docker-image.yml@v1
    permissions: { contents: read, packages: write }
    with:
      image: ghcr.io/laudro/<name>
  bump-tag:
    needs: image
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    uses: laudro/ci/.github/workflows/bump-tag.yml@v1
    permissions: { contents: write }
    with:
      image: ghcr.io/laudro/<name>
  release-tag:
    needs: image
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    uses: laudro/ci/.github/workflows/release-tag.yml@v1
    permissions: { contents: write, packages: write }
    with:
      image: ghcr.io/laudro/<name>
```

A pnpm package (see `laudro/sdk`, `.github/workflows/ci.yml`):

```yaml
jobs:
  check:
    uses: laudro/ci/.github/workflows/pnpm-check.yml@v1
    permissions: { contents: read }
    with:
      scripts: lint format:check typecheck test build check:pack
      publish-dry-run: .
```

The inputs of each workflow are described at the top of its file.

Not here on purpose: npm publishing. npm trusted publishing (OIDC) works only on GitHub-hosted runners, and each package's trusted publisher names its own workflow file. The release workflows of `sdk`, `site-kit` and `skills` stay in those repos.

A required status check on a calling repo gets the name `<caller job name> / <called job id>`, for example `Lint, typecheck, test, build / check`. Update the repo's ruleset when a job moves here.

## Change a workflow

1. Open a PR here. `self-test` lints every workflow (actionlint) and builds `test/Dockerfile` with `docker-image.yml`.
2. Merge it. Add a line to `CHANGELOG.md`.
3. Release: tag the merge commit `v1.N.M` and move `v1` to it:
   `git tag v1.N.M && git tag -f v1 && git push origin v1.N.M && git push -f origin v1`.
   Every caller of `@v1` uses it from its next run.

A change that breaks callers (an input removed or renamed, a new required input) gets `v2`.
Callers move to `@v2` one by one.

Access: Settings > Actions > General > Access is "Accessible from repositories in the laudro organization".
