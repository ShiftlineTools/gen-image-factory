# Renovate Setup

Renovate is configured in [`renovate.json`](../renovate.json) at the repository root. This document replaces the former `DEPENDABOT_SETUP.md` and lists the manual GitHub UI steps that repository files cannot enforce.

## How automation works

- Renovate opens dependency PRs; Dependabot version updates and the `dependabot-auto-merge.yml` workflow have been removed.
- **Auto-merge:** only root `package.json` `devDependencies` with `patch`/`minor` updates are eligible for auto-merge, and only after the required CI checks pass (`automerge: true` + `platformAutomerge: true`).
- **Manual review always:** `electron`, `sqlite3`, `sharp`, all major updates, production `dependencies` `patch`/`minor`, `website/package.json` updates, and all vulnerability alerts (`vulnerabilityAlerts.automerge: false`). Vulnerability alerts are kept manual so the forced vulnerability-alert rule cannot override the exceptions above, and because vulnerability alerts skip `minimumReleaseAge`/cooldown by default.
- **CI gate:** Renovate relies on the existing `.github/workflows/ci.yml` checks and branch protection required checks: `Build`, `Socket.dev Supply Chain Scan`, `Semgrep Security Scan`, `Test Suite`, `npm Audit (High Severity)`. No new workflow is added.
- **Schedule:** weekly, before 9:00 AM UTC on Monday (`schedule: ["before 9am on monday"]`, `timezone: "UTC"`). `prConcurrentLimit` is 10; vulnerability alerts have their own limit of 5.
- **Labels:** regular PRs get `dependencies` and `automated`; vulnerability-alert PRs get `security`.

### Current CI gate note

At the time of this migration (2026-12-26), `npm Audit (High Severity)` is required by branch protection and fails on 21 high production vulnerabilities. Branch protection is intentionally unchanged for this migration. Clearing that backlog is a separate follow-up story; until it is done, Renovate auto-merge will not trigger for any PR (including root `devDependencies` patch/minor). This is expected and accepted.

## Important: Dependency graph and Dependabot alerts must stay enabled

Deleting `.github/dependabot.yml` stops Dependabot **version updates**, and disabling Dependabot **security updates** stops Dependabot's PR creation. It does **not** mean Dependabot alerts should be disabled.

**GitHub's Dependency graph and Dependabot alerts must remain enabled even after `.github/dependabot.yml` is deleted.** Renovate reads those alerts to power `vulnerabilityAlerts`; if they are turned off, Renovate cannot open vulnerability-fix PRs. The Renovate GitHub App also needs `Dependabot alerts: read` permission.

## Manual GitHub UI steps

1. **Install the Renovate GitHub App** (Mend Renovate) on `ShiftlineTools/gen-image-factory`. Verify it has `Dependabot alerts: read` permission.
2. **Keep the Dependency graph and Dependabot alerts enabled** — Settings → Code security. They must remain enabled after `.github/dependabot.yml` is deleted (Renovate reads them).
3. **Disable Dependabot security updates** — Settings → Code security → Dependabot security updates → Disable. This stops Dependabot's remaining PR creation (including for `website/package.json`).
4. **Verify "Allow auto-merge"** — Settings → General → Pull requests → Allow auto-merge (currently enabled).
5. **Leave branch protection unchanged** — Settings → Branches → main protection: required checks remain `Build`, `Socket.dev Supply Chain Scan`, `Semgrep Security Scan`, `Test Suite`, `npm Audit (High Severity)`. Keep `npm Audit (High Severity)` required; auto-merge stays blocked until the vulnerability-backlog follow-up clears the 21 high production vulnerabilities (accepted).
6. **Close any remaining open Dependabot PRs** and optionally delete their branches. As of 2026-12-26 there were 24 open Dependabot PRs (14 `/website`, 10 root).
7. **Confirm Renovate onboarding** — after `renovate.json` lands, verify the Dependency Dashboard issue is created and the first scan completes.
8. **Run a Renovate dry-run** — confirm vulnerability-alert PRs do not auto-merge and the manual exceptions (`electron`, `sqlite3`, `sharp`, major, production `patch`/`minor`, `website/`) hold.

## Verification

```bash
# Validate renovate.json against the Renovate schema
npx --yes --package renovate -- renovate-config-validator --strict
```

Local dry-run (optional pre-check):

```bash
LOG_LEVEL=debug npx --yes --package renovate -- renovate --platform=local --repository-cache=reset
```

Local platform notes:

- The local platform builds its file list from `git ls-files`, so an untracked `renovate.json` is not loaded. Either commit it first or temporarily use `git add -N renovate.json` for the dry-run (then reset the index).
- The local platform does not fetch GitHub vulnerability alerts (log: `No vulnerability alerts found (repository=local)`), and it runs in lookup-only mode. Confirm vulnerability-alert behavior after the Renovate GitHub App is installed and has `Dependabot alerts: read`.
- The local platform warns `GitHub token is required for some dependencies` for dependencies whose source URLs require a GitHub token; this is a dry-run environment warning, not a `renovate.json` error.
- Renovate 45 requires Node `^24.22.3 || ^26.13.1`. On Node 22, the unpinned `npx --yes --package renovate --` command resolves to Renovate 42.99.0 (which supports local dry-run); an explicit Renovate 45 local dry-run on Node 22 fails with `RegExp.escape is not a function`. The config validator passes on both 42.99.0 and 45.54.4.

Manual post-install verification:

- The Renovate Dependency Dashboard issue exists.
- Dependency graph and Dependabot alerts are enabled in Settings → Code security.
- Dependabot security updates are disabled.
- No open Dependabot PRs remain.
- A Renovate PR opens and waits for the existing `ci.yml` checks.
- The dry-run confirms vulnerability-alert PRs remain manual.

## Files changed by this migration

- Added: `renovate.json`
- Added: `.github/RENOVATE_SETUP.md`
- Removed: `.github/dependabot.yml`
- Removed: `.github/workflows/dependabot-auto-merge.yml`
- Removed: `.github/DEPENDABOT_SETUP.md`
- Unchanged: `.github/workflows/ci.yml`, `.github/workflows/release.yml`, `.github/release-notes-config.json`, `.github/workflows/deploy-site.yml`, `.github/workflows/codeql-scheduled.yml`, `.github/workflows/e2e-tests.yml`
