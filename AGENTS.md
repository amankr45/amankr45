# Repository Guidelines

This repository hosts the GitHub profile `README.md` for `amankr45` and an automated GitHub Actions workflow that generates and publishes the Pac-Man contribution graph SVGs to the `output` branch.

## Workflow Architecture

- **`.github/workflows/pacman.yml`**:
  - Runs on a 12-hour cron schedule (`0 */12 * * *`) and `workflow_dispatch`.
  - Uses deny-all default permissions (`permissions: {}`) and a fixed concurrency group (`pacman-contribution-graph`, `cancel-in-progress: false`) to serialize pushes to `branch: output`.
  - **`generate` job** (`permissions: contents: read`): Checks out the repository with `persist-credentials: false`, runs `Platane/snk/svg-only` to generate `dist/pacman-contribution-graph.svg` and `dist/pacman-contribution-graph-dark.svg`, then uploads `dist` via `actions/upload-artifact` (`retention-days: 1`).
  - **`deploy` job** (`needs: generate`, `permissions: contents: write`): Checks out the repository, downloads the artifact into `dist/`, and publishes to `branch: output` via `JamesIves/github-pages-deploy-action`.
  - All `uses:` references must be pinned to verified 40-character commit SHAs with a trailing version comment (e.g. `# v4.4.0`).
- **`.github/dependabot.yml`**:
  - Configured for the `github-actions` ecosystem to open weekly pull requests updating pinned action SHAs.

## Local Validation Commands

Run these checks locally before opening a pull request that modifies GitHub Actions workflows or Dependabot configuration:

### 1. Lint workflows with `actionlint`

```bash
actionlint .github/workflows/pacman.yml
```

### 2. Validate YAML syntax

```bash
python3 -c 'import yaml; yaml.safe_load(open(".github/workflows/pacman.yml")); yaml.safe_load(open(".github/dependabot.yml")); print("YAML syntax OK")'
```

### 3. Validate against official JSON Schemas

Using `check-jsonschema` (install via `pip install check-jsonschema`):

```bash
check-jsonschema --builtin-schema vendor.github-workflows .github/workflows/pacman.yml
check-jsonschema --builtin-schema vendor.dependabot .github/dependabot.yml
```

### 4. Verify pinned action commit SHAs

Confirm every `uses:` entry uses a 40-character commit SHA and resolves upstream:

```bash
grep -E 'uses:\s+' .github/workflows/pacman.yml
```

To verify a specific pinned SHA against its upstream repository:

```bash
git ls-remote --tags https://github.com/<owner>/<repo>.git | grep <commit-sha>
```

## GitHub Rulesets & Branch Protection

Repository branch protection is version-controlled in `.github/rulesets/protect-main.json` and synchronized to GitHub via `.github/scripts/sync-rulesets.sh` (requires `jq` and `gh` authenticated with repository Administration permissions).

### Branch Scope & `output` Branch Guardrail

- `.github/rulesets/protect-main.json` targets `~DEFAULT_BRANCH` (`main`) **only**—never `~ALL`.
- It enforces pull request reviews, blocks branch deletion, and blocks force pushes on `main` without requiring pull-request status checks (since `.github/workflows/pacman.yml` runs only on `schedule` and `workflow_dispatch`).
- Keeping `branch: output` out of the ruleset ensures scheduled and manual runs of `.github/workflows/pacman.yml` can continue publishing generated SVGs to `branch: output` without permission errors.

### Ruleset Validation, Drift Audit, and Apply Commands

- **Validate manifests offline**:
  ```bash
  .github/scripts/sync-rulesets.sh --validate-local
  ```
- **Audit live GitHub Rulesets for drift** (exits non-zero if any discrepancy is found):
  ```bash
  .github/scripts/sync-rulesets.sh --check
  ```
- **Apply or update GitHub Rulesets idempotently**:
  ```bash
  .github/scripts/sync-rulesets.sh --apply
  ```
- **Verify active rulesets via GitHub API**:
  ```bash
  gh api repos/amankr45/amankr45/rulesets
  gh api repos/amankr45/amankr45/rules/branches/main
  ```

### Local Validation Parity

Run the workflow and schema validation commands in [Local Validation Commands](#local-validation-commands) before opening a pull request that modifies `.github/workflows/pacman.yml` or `.github/dependabot.yml`.
