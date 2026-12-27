# Changelog

All notable changes to **CortexRadar** are documented in this file.

## [Unreleased]

### Added
- Continuous Integration workflow (`.github/workflows/ci.yml`) testing Python 3.11–3.13 and validating `config.yaml` on pushes, pull requests, and manual dispatches.
- Automated weekly dependency monitoring via `.github/dependabot.yml` (`pip` and `github-actions`).
- Community templates (`.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md`) and `SECURITY.md`.

### Changed
- Upgraded `.github/workflows/daily_update.yml` to support configurable `GIT_AUTHOR_NAME` and `GIT_AUTHOR_EMAIL` repository Actions variables (defaulting to `github-actions[bot]`), off-peak UTC scheduling (`17 2 * * *`), and `actions/checkout@v7`.
