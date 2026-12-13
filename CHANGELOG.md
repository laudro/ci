# Changelog

## [1.1.0] - 2026-12-13

### Added

- `pnpm-check.yml`: install, scripts, extra checks and npm publish dry run for a pnpm package.
- `github-release.yml`: tag and GitHub release from `package.json` and `CHANGELOG.md`, optional `git archive` asset.

## [1.0.0] - 2026-12-13

### Added

- `docker-image.yml`, `bump-tag.yml` and `release-tag.yml`: the image pipeline that 7 laudro repos had copied. On the Avrea runners, actions pinned to SHAs, Docker layer cache on.
- `self-test.yml`: actionlint and a test build on every PR.
