# Debugging generation failures

Read this when a generator runs but the output is empty, wrong, or fails
silently. For installation and import errors, the **besser-troubleshooting**
skill is the right place; use this reference when generation itself
misbehaves.

## Generator produces no output (no file, no exception)

1. Validate the model first: `model.validate()`. Fix the errors and read the
   warnings: each names the generator it affects.
2. Confirm `output_dir` exists or is writable. Generators auto-create it
   with `os.makedirs(..., exist_ok=True)`, but unusual permission setups
   can still fail.
3. For `TerraformGenerator`: a missing `config_file` or a provider other than
   Google and AWS is only logged. Turn logging on:
   `import logging; logging.basicConfig()`.

With the command, `besser generate` exits with status 1 and prints the last log
lines when a generator wrote no file.

## `InvalidDefaultValueError`

The `default_value` of an attribute is not a literal of its type:

- an enumeration: give the literal's **name** as a string,
  `default_value="MEMBER"`, not the literal object;
- `"abc"` for an `int`, an expression, or an empty default of a non-string type:
  give a plain value, or leave the default out and set it in your own code.

## Generator produces wrong content

- **Class names**: names with spaces or hyphens raise `ValueError` at
  *model construction* time. Other invalid identifiers (`2nd`) raise
  `InvalidIdentifierError` at generation time.
- **Associations**: each `BinaryAssociation` needs exactly two ends. Each
  end's `type` must point to a class included in `model.types`.
- **Inheritance**: circular inheritance (`A → B → A`) is caught by
  `model.validate()`.
- **A rule is missing**: search the output for `NOT enforced`. See the
  besser-user skill's `references/ocl.md`.

## SQLAlchemy / SQL specifics

- **`ValueError: Invalid DBMS`**: only `sqlite`, `postgresql`, `mysql`,
  `mssql`, `mariadb`, `oracle` are valid. Note: **`postgresql`, not
  `postgres`** — even the BESSER docs occasionally got this wrong.
- **Missing primary keys**: without an `is_id=True` attribute, SQLAlchemy
  auto-generates an `id` column. Mark one attribute as `is_id=True` if
  you need control.
- **`NOT NULL constraint failed: book.id` on every create of a class with an
  abstract parent**: the hierarchy has an `is_id` attribute. Use
  `is_external_id=True` instead, or make the parent concrete.
- **Association tables**: many-to-many produces a join table whose name
  is the association name, lowercased (not the class names).

## Django specifics

- **Django not installed**: `RuntimeError: The Django generator needs Django`.
  Run `pip install "besser[django]"`.
- **`CalledProcessError` from `startproject`**: the project name is not a valid
  identifier (`my-shop`). Django's own message is printed above it.
- **`No main page found`** (logged): the GUIModel has no screen with
  `is_main_page=True`. Generation continues.
- **The target folder holds something else**: generating over an earlier Django
  project works; a non-empty folder without `manage.py` is refused.

## WebApp specifics

- **`gui_model=None`** raises `AttributeError` when `ReactGenerator` tries
  to access GUI elements. Always pass a `GUIModel`.
- **Port conflicts**: defaults are 3000 / 8000 / 8765. Edit the generated
  `docker-compose.yml` if those are taken.
- **Docker daemon not running**: `docker compose up --build` requires
  Docker to be active.
- **`unable to open` / missing column after a model change**: the SQLite volume
  holds the old tables. Remove it while you develop: `docker compose down -v`
  (its data is lost).

## Backend specifics

- **Invalid HTTP method names** are silently filtered (no warning is
  emitted by `BackendGenerator`). Spell-check method strings.
- **Docker image push fails**: `docker_image=True` requires the `docker`
  Python package and Docker Hub credentials in a config INI file.

- **Your route in `extensions.py` is never called**: a generated route answers
  first. The app logs which one at startup. Register yours in `before_routers(app)`.
- **`500` after a model change**: the SQLite file in `data/` holds the old tables.
  The message names the column. Delete the file while you develop.

## regenerate() refuses

| Error | Meaning | Do |
|-------|---------|-----|
| `UnrecordedOutputError` | Generated files, but no `.besser_generated.json` | `regenerate(adopt=True)` once with the model they came from |
| `ConflictsPendingError` | Conflict markers of the last run are still there | Remove them, then run again |
| `MergeNeedsPygit2Error` | There is an edit to merge and no merge library | `pip install "besser[regen]"` |
| `NotRecordableError` | No `output_dir`, a generator that does not take part, or a Spec-Driven Agent app | Pass `output_dir`; else use `generate()` into another folder and compare |

All are subclasses of `besser.generators.regeneration.RegenerationError`.

## Template rendering errors

`jinja2.TemplateNotFound` or `jinja2.UndefinedError` usually mean:

- the generator's template directory is missing or corrupted.
- BESSER was installed without templates (rare).
- Fix: `pip install --force-reinstall besser`, or `pip install -e .` from
  the repo root, then re-run.

## React generator: visible `[[ ]]` markers

The React generator uses non-standard Jinja delimiters (`[[` / `]]`) to
avoid conflicts with JSX. Raw `[[ ]]` in generated files means the
template render failed silently — check console for Jinja errors.

## Composite generator failures

Several generators are composites — a failure inside a sub-generator can
look like a failure of the wrapper:

```
WebAppGenerator
  ├── ReactGenerator          → frontend/
  ├── BackendGenerator        → backend/
  │     ├── RESTAPIGenerator  → main_api.py, database.py, bal_stdlib.py,
  │     │                       routers/<class>.py (one per class)
  │     ├── PydanticGenerator → pydantic_classes.py
  │     └── SQLAlchemyGenerator → sql_alchemy.py
  └── BAFGenerator (optional) → agent/

SQLGenerator
  └── SQLAlchemyGenerator (temp) → subprocess → .sql file
```

When debugging composite failures, trace which sub-generator the error
originates in — the error rarely lives in the orchestrator.
