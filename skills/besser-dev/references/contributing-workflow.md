# Code Style, Commits, PRs, and Release

## Code style

- PEP 8 with 4-space indentation.
- Type hints for public APIs; PEP 257 docstrings.
- Import order: standard library, third-party, local modules.
- `snake_case` functions/variables, `PascalCase` classes, `UPPER_CASE` constants.
- No wildcard imports, no implicit re-exports.
- 120-char line limit. The `ruff` rules and the import layers live in
  `pyproject.toml`. CI runs both; no black/pre-commit hooks are configured:

  ```bash
  pip install ruff import-linter==2.15
  ruff check besser/
  lint-imports
  ```

## Commit messages

Use Conventional Commits:

```
feat: add Terraform generator for AWS EKS
fix: correct multiplicity parsing for 0..* associations
refactor: extract shared template helpers to besser.utilities
docs: document QiskitGenerator usage
test: add round-trip tests for GUI model converter
```

## Pull request workflow

1. Create a topic branch off `development`:
   `git fetch upstream && git checkout -b feature/add-my-generator upstream/development`.
   Prefixes: `feature/`, `fix/`, `docs/`, `refactor/`, `test/`, `chore/`.
2. Make focused, logically grouped commits.
3. Run tests and linters locally (see `testing.md`).
4. Build docs: `python docs/check_docs.py` (see `docs-and-build.md`).
5. Rebase on latest `development`: `git fetch upstream && git rebase upstream/development`.
6. Push and open the PR against **`development`**. GitHub proposes `master`, which
   only holds releases: change it.
7. Fill in the PR template: description, tests executed, extra context.
8. Two maintainer approvals required for merge (one approval enough after 14 days).

## Cross-repo changes (BESSER + frontend)

When changes affect both BESSER and the web editor frontend:

1. Implement and commit WME changes in the [WME repo](https://github.com/BESSER-PEARL/BESSER-WEB-MODELING-EDITOR).
2. Implement BESSER changes in this repo.
3. Update the submodule pointer:
   ```bash
   cd besser/utilities/web_modeling_editor/frontend
   git fetch && git checkout <commit>
   cd ../../../..
   git add besser/utilities/web_modeling_editor/frontend
   ```
4. Link the two PRs so reviewers merge in correct order.

Don't touch the frontend submodule unless explicitly required — UI changes
go to the upstream WME repo.

## CI / Release

- **CI**: `.github/workflows/ci.yml` runs on every PR to `master`/`development`:
  pytest (Python 3.11 and 3.12), `ruff` and `lint-imports`, a comparison of the
  OpenAPI schema with the editor's, a build of the wheel, and the docs check. Run
  tests locally before pushing too.
- **Release**: triggered by creating a GitHub Release. The
  `python-publish.yml` workflow builds and publishes to PyPI using
  `PYPI_API_TOKEN`.
- **Version**: defined in `setup.cfg` under `[metadata] version`.
- **Release notes**: one RST file per version in `docs/source/releases/v<major>/`,
  listed in `docs/source/releases/v<major>.rst`.
