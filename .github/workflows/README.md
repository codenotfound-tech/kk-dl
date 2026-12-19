# CI/CD Workflows

## CI — Pull Request & Main Branch Checks

Trigger: `push` to `main`, `pull_request` targeting `main`

Runs automatically on pushes and PRs against `main`:
- **Environment**: Python 3.12 on Ubuntu (`ubuntu-latest`)
- **Steps**: `ruff check`, `ruff format --check`, `mypy`, `pytest --cov=src/`

All steps must pass before merging.

## CD — Automatic Release & Publishing

Trigger: Runs automatically after the `CI` workflow succeeds on a `push` to `main`.

If `CI` fails, the CD workflow does **not** build, publish, or tag anything. When `CI` passes, it checks whether `version` in `pyproject.toml` already has a `v<version>` git tag; if not, it:
1. Builds the sdist and wheel (`python -m build`)
2. Publishes the package to PyPI using `secrets.PYPI_TOKEN`
3. Creates and pushes the `v<version>` git tag on the tested commit
4. Creates a GitHub Release with auto-generated release notes

If the `v<version>` tag already exists, the workflow skips releasing and exits cleanly.

## Branch Protection (`main`)

To block failing PRs and direct pushes from reaching `main`, enable a GitHub Ruleset or Branch Protection Rule on `main`:
- **Require a pull request before merging** (blocks direct pushes to `main`)
- **Require status checks to pass before merging** → select `ci` (and enable **Require branches to be up to date before merging**)
- **Do not allow bypassing the above settings** (recommended)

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
