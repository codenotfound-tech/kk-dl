# CI/CD Workflows

## CI — Pull Request Checks

Trigger: `pull_request` targeting `main`

Runs automatically on PRs against `main`:
- **Environment**: Python 3.12 on Ubuntu (`ubuntu-latest`)
- **Steps**: `ruff check`, `ruff format --check`, `mypy`, `pytest --cov=src/`

All steps must pass before merging.

## CD — Automatic Release & Publishing

Trigger: `push` to `main` (e.g., when a PR is merged) or manual `workflow_dispatch`.

Checks whether `version` in `pyproject.toml` already has a `v<version>` git tag; if not, it:
1. Builds the sdist and wheel (`python -m build`)
2. Publishes the package to PyPI using `secrets.PYPI_TOKEN`
3. Creates and pushes the `v<version>` git tag
4. Creates a GitHub Release with auto-generated release notes

If the `v<version>` tag already exists, the workflow skips releasing and exits cleanly.

## Branch Protection (`main`) — Required

Because CI runs on PRs and CD runs directly on `push` to `main`, enforce a GitHub Ruleset or Branch Protection Rule on `main`:
- **Require a pull request before merging** (blocks direct pushes to `main`)
- **Require status checks to pass before merging** → select `ci` (and enable **Require branches to be up to date before merging**)
- **Do not allow bypassing the above settings** (including admins)

## Creating a Release

```bash
# 1. Ensure main is up to date
git checkout main
git pull origin main

# 2. Choose version based on changes:
#    0.3.0 — new features or breaking changes (middle number)
#    0.2.1 — bug fixes, minor improvements (last number)
#    1.0.0 — major release (first number)

# 3. Update version in pyproject.toml, src/kk_dl/__init__.py, and tests/test_kk_dl.py
git add pyproject.toml src/kk_dl/__init__.py tests/test_kk_dl.py
git commit -m "chore: bump version to 0.2.1"

# 4. Push (or merge PR) to main
git push origin main
```

The CD workflow will automatically build, publish to PyPI, tag `v0.2.1`, and create the GitHub Release.
