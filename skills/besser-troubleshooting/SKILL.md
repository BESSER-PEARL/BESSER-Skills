---
name: besser-troubleshooting
description: >
  Diagnose and fix BESSER errors fast. Use this skill whenever the user is
  staring at a Python traceback, ImportError, ModuleNotFoundError, ValueError,
  TypeError, AttributeError, jinja2.TemplateNotFound,
  subprocess.CalledProcessError, or any other failure originating from
  BESSER (besser.BUML, besser.generators, besser.utilities). Covers
  installation failures (`pip install besser` errors, a missing extra such
  as `besser[django]`, Python version mismatches, Windows venv path
  quirks), `besser: command not found`, exit statuses and refusals of the
  `besser` command (CLI), import errors (`String` vs `StringType`, missing
  `bocl`, `antlr4-python3-runtime` version mismatch), model
  construction errors (spaces or hyphens in names, duplicate enum literals,
  invalid multiplicities, generalization-to-self, more than one is_id per
  class), generator crashes (Invalid DBMS, InvalidDefaultValueError, Django
  subprocess failures, missing GUIModel for WebApp, invalid Qiskit
  backend), generated agents that do not start, Docker and deployment problems (port conflicts, docker-compose
  vs docker compose, missing system libs in slim images), OCL constraint
  parse failures, and model-to-output drift (changes not appearing in
  regenerated code). Trigger on any error message that mentions `besser`
  in the traceback, even if the user does not explicitly ask for
  troubleshooting. Provides a minimal-reproduction template and quick
  diagnostic commands; defer to besser-generators for non-error questions
  about specific generator behavior.
license: Apache-2.0
compatibility:
  - claude-code
  - cursor
  - cline
  - windsurf
  - copilot
metadata:
  author: BESSER-PEARL
  version: "0.3.0"
  repository: https://github.com/BESSER-PEARL/BESSER-Skills
---

# BESSER Troubleshooting

Quick reference for diagnosing and fixing common issues. Organized by
symptom. This file is a fast lookup you scan top-to-bottom or search. Only the
messages of the `besser` command are apart, in `references/command-line.md`.

---

## Installation Issues

### An extra is missing

`pip install besser` installs the modeling library and the generators. Other parts
are extras. The error usually names the one to install:

| You see | Install |
|---------|---------|
| `The Django generator needs Django` | `pip install "besser[django]"` |
| `ModuleNotFoundError: No module named 'bocl'` | `pip install "besser[ocl]"` |
| `MergeNeedsPygit2Error: ... needs pygit2` | `pip install "besser[regen]"` |
| A generated app cannot import `psycopg2`, `pymysql`, `pyodbc` or `oracledb` | `pip install "besser[db]"` |
| `No module named 'torch'` in a generated network | `pip install "besser[nn]"` |
| `besser mcp` needs the MCP SDK | `pip install "besser[mcp]"` (only where the `besser` command exists) |

### A database driver does not install

`besser[db]` installs drivers that may need system libraries. No generator needs
them: they are only for running generated code against that database.

| Driver | Requires | Fix (Ubuntu/Debian) | Fix (macOS) |
|--------|----------|---------------------|-------------|
| `psycopg2-binary` | PostgreSQL client libs | `apt install libpq-dev` | `brew install postgresql` |
| `pyodbc` | ODBC driver manager | `apt install unixodbc-dev` | `brew install unixodbc` |

### `pip install -e .` fails or installs nothing

- Must be run from the repository root (where `setup.cfg` and `pyproject.toml` live; `setup.cfg` holds the package metadata and `python_requires`).
- Requires `setuptools>=62.3` and `wheel`. Upgrade first: `pip install --upgrade setuptools wheel`.
- Check you're in the right virtual environment: `which python` (Unix) or `where python` (Windows).

### Python version incompatibility

BESSER requires **Python 3.11+** (enforced by `python_requires = >=3.11` in setup.cfg). Check with:

```bash
python --version
```

If you're on 3.10 or earlier, upgrade Python or use `pyenv`/`conda` to manage versions.

### `besser: command not found`

First check which of these it is:

```bash
pip show besser                  # is BESSER installed in this environment?
python -m besser --version       # does this BESSER have the command?
```

- `No module named besser.__main__`: this BESSER has no command. BESSER 9.0.1 has
  none, and installing it again does not add one. Use the Python API. Do not
  install another package to get a `besser` command.
- `python -m besser` works: the environment's `bin` (`Scripts` on Windows) folder is
  not on `PATH`. Activate the environment, or keep using `python -m besser`.
- `besser-wme-backend` is another script: it starts the web editor's backend.

### Windows-specific: `venv\Scripts\activate` not found

The activation path is `venv\Scripts\activate` (capital S). A common mistake in
some docs is `venv\Script\activate` (missing the 's') — this will fail.

```cmd
:: Correct:
venv\Scripts\activate
```

---

## Import Errors

### `ModuleNotFoundError: No module named 'besser'`

1. **Not installed**: Run `pip install -e .` from the repo root, or `pip install besser`.
2. **Wrong environment**: Activate your venv first (`source venv/bin/activate` or `venv\Scripts\activate`).
3. **Multiple Python installs**: `pip` and `python` may point to different installations. Use `python -m pip install -e .` to ensure alignment.

### `ImportError: cannot import name 'X' from 'besser.BUML.metamodel.structural'`

Check the exact name. Common mistakes:

| Wrong | Correct |
|-------|---------|
| `String` | `StringType` |
| `Integer` | `IntegerType` |
| `Float` | `FloatType` |
| `Boolean` | `BooleanType` |
| `Date` | `DateType` |
| `DateTime` | `DateTimeType` |
| `Association` | `BinaryAssociation` (for 2-end associations) |

The primitive types are **singleton instances**, not classes. You import them
directly: `from besser.BUML.metamodel.structural import StringType`.

### `ImportError` related to `bocl`

Evaluating OCL on objects needs the `bocl` package, which is not in the base
install. The extra brings the version that fits your BESSER:

```bash
pip install "besser[ocl]"
```

Parsing OCL (`parse_ocl`) and every generator work without it.

### `ImportError` related to `antlr4`

The PlantUML parser requires `antlr4-python3-runtime>=4.13.1`. The runtime version
must be compatible with the grammar files shipped with BESSER. Install:

```bash
pip install "antlr4-python3-runtime>=4.13.1"
```

If you get runtime parse errors after upgrading, the ANTLR runtime version may be
too new for the shipped grammar. Pin to `4.13.1` or `4.13.2`.

### `plantuml_to_buml()` parses but the model is empty or wrong

The converter only handles a subset of PlantUML class-diagram syntax. If a
`.plantuml` file converts without error but yields missing classes,
associations, or attributes, the input likely used unsupported notation
(n-ary associations, non-class diagrams, stereotypes/OCL) rather than a
BESSER bug. See the besser-user skill's `references/plantuml.md` for the
exact supported subset, then adjust the diagram or add the missing pieces in
Python after conversion.

### `ImportError` for optional packages

These packages are only needed for specific features:

| Package | Needed for | Install |
|---------|-----------|---------|
| `deep_translator` | Agent personalization (translation) | `pip install deep-translator` |
| `docker` | Pushing an image with `BackendGenerator(docker_config_path=...)` | `pip install "besser[docker]"` |
| `qiskit` | Running generated quantum circuits | `pip install qiskit` |
| `torch` / `tensorflow` | Running generated NN code | `pip install torch` / `pip install tensorflow` |

---

## Model Construction Errors

### `ValueError: 'My Name' is invalid. Name cannot contain spaces.`

All B-UML names (classes, attributes, associations, etc.) must not contain spaces.
Use underscores: `My_Name`.

### `ValueError: 'my-name' is invalid. Hyphens are not allowed; use '_' instead.`

Replace hyphens with underscores: `my_name`.

### `ValueError: Invalid primitive data type`

Valid primitive type names for `PrimitiveDataType(name)`: `int`, `float`, `str`,
`bool`, `time`, `date`, `datetime`, `timedelta`, `any`.

More commonly, use the pre-built singletons: `StringType`, `IntegerType`, etc.

### `ValueError: A class cannot have more than one attribute marked as 'id'`

Only one `Property` per class can have `is_id=True`. Pick one primary key attribute.

### `... is not a valid identifier`

`validate()` reports it, and the Python generators raise `InvalidIdentifierError`.
Names start with a letter or `_` and hold letters, digits and `_` only.

### `InvalidDefaultValueError`

The `default_value` is not a literal of the attribute's type. For an enumeration,
give the literal's name as a string: `default_value="ACTIVE"`, not the literal
object. Expressions are not allowed.

### `at least one end must be navigable`

A `BinaryAssociation` needs a navigable end, and the part end of a composition must
be navigable. Remove `is_navigable=False` from one end.

### `ValueError: A binary association must have exactly two ends`

`BinaryAssociation` requires a set of exactly 2 `Property` objects as ends.
Check that you're passing `ends={end1, end2}` with both ends.

### `ValueError: A class cannot be a generalization of itself`

`Generalization(general=A, specific=A)` is not allowed. Check that `general` and
`specific` are different classes.

### `ValueError: The model cannot have types with duplicate names`

Two types in your `DomainModel` share the same name. Each class, enumeration, and
data type must have a unique name within the model.

### `ValueError: Invalid min/max multiplicity`

- `min_multiplicity` must be >= 0.
- `max_multiplicity` must be > 0 and >= min.
- Use `"*"` or `UNLIMITED_MAX_MULTIPLICITY` (9999) for "many".

### `ValueError: An enumeration cannot have two literals with the same name`

Each `EnumerationLiteral` within an `Enumeration` must have a unique name.

### `TypeError: Expected Property instance, but got X`

Association ends must be `Property` instances, not classes or strings:
`Property(name="...", type=SomeClass, multiplicity=Multiplicity(...))`.

---

## Validation Errors

### `model.validate()` reports errors

`DomainModel.validate()` checks structural consistency. Each message says what is
wrong and how to fix it. The most common errors:

| Error message | Meaning | Fix |
|---------------|---------|-----|
| `... references ... which is not in the domain model` | A generalization, association end, attribute type or constraint uses something that is not in `types` | Add it to the model's `types` |
| `Circular inheritance detected` | A → B → A inheritance loop | Fix the generalization chain |
| `defines attribute ... which already exists in a parent class` | A subclass repeats an inherited attribute | Remove it from the subclass |
| `defines method ... with the name of one of its attributes or association ends` | One name for two members | Rename the method |
| `has the default ..., which is not a literal of its enumeration` | A misspelled enumeration default | Use a literal's name |

**Warnings** do not fail validation, but each one names generators whose output
breaks. Two to act on:

- `Mandatory creation cycle`: each class needs an object of the other first, so the
  generated API can create neither. Make one end optional (`0..1` or `0..*`).
- `Attribute 'id' is not the identifier`: mark it `is_id=True`, or rename it.

Always call `model.validate()` before running generators to catch these early.

### OCL constraint validation failures

`model.validate()` checks only that a constraint's context class is in the model. It
does not parse the OCL text. Parse it yourself to find a mistake:

```python
from besser.BUML.notations.ocl import parse_ocl

for constraint in model.constraints:
    parse_ocl(constraint.expression, model)   # raises BOCLSyntaxError with the place
```

`besser validate model.py` does the same where the `besser` command exists.

| Problem | Effect | Fix |
|---------|--------|-----|
| Context class not in `types` | `validate()` error | Add the class |
| Syntax error, or an attribute that does not exist | Generation still runs, and the rule becomes a `TODO` comment in `pydantic_classes.py` | Correct the text |
| Valid OCL the generator cannot enforce | Same comment: `NOT enforced` | Write the rule in your own code |

Which rules a generator enforces: the besser-user skill's `references/ocl.md`.

---

## Generator Failures (quick reference)

This skill is the fast lookup for a generator error *message*: the table
maps symptom → likely cause → first fix. For *wrong-output* debugging (a
generator that runs but produces nothing or the wrong content) and
per-generator deep dives, defer to the **besser-generators** skill's
`references/debugging.md`.

| Symptom | Likely cause | First fix |
|---------|--------------|-----------|
| `ValueError: Invalid DBMS` | DBMS string is not one of `sqlite`, `postgresql`, `mysql`, `mssql`, `mariadb`, `oracle` | Use exactly `postgresql` (not `postgres`) |
| `ValueError: Invalid backend` (Qiskit) | `backend_type` is not `aer_simulator`, `fake_backend`, or `ibm_quantum` | Pick a valid backend |
| `RuntimeError: The Django generator needs Django` | Django is an extra | `pip install "besser[django]"` |
| `subprocess.CalledProcessError` (Django) | The project or app name is not a valid identifier, such as `my-shop` | Rename it |
| `RuntimeError` from `SQLGenerator` | The DDL could not be produced; the message holds the cause | Fix the model as it says |
| `'NoneType' object has no attribute 'modules'` (`WebAppGenerator`) | `gui_model=None` was passed | Build a `GUIModel` first (see the besser-user skill's `references/gui-models.md`) |
| `RegenerationError` and its subclasses | `regenerate()` refuses the folder | See `references/debugging.md` in besser-generators |
| `jinja2.TemplateNotFound` | BESSER package corrupted or templates missing | `pip install --force-reinstall besser` |
| Raw `[[` `]]` in generated React files | ReactGenerator template rendering failed silently | Check console for Jinja errors; React uses `[[ ]]` to avoid JSX clashes |

A generator that produces *no file and no error* is a debugging case →
`references/debugging.md` in besser-generators.

### A generated agent does not start

| Error when you run the agent | Cause | Fix |
|------------------------------|-------|-----|
| `BodySignatureError` | A body function without `session: Session` | Annotate the parameter exactly so in the model, then generate again |
| `Wrong Event Condition Function Signature!` | A condition function with two parameters | Take `session` only |
| `unexpected keyword argument 'num_words'` | The model sets `SimpleIntentClassifierConfiguration` | Remove it: the default does the same |
| `NameError` for a name of your model file | A function is copied alone | Put its imports and values inside the function |
| `No module named 'torch'` | An agent without an LLM trains a local classifier | `pip install "besser-agentic-framework[torch]"`, or add an LLM |
| An error about empty embeddings at start-up | The folder of a RAG holds no document | Put the PDF files there |

The rules in full: the besser-user skill's `references/agents.md`.

---

## The `besser` Command

Exit status 0 is done, 1 is "it ran and failed", 2 is "it could not run". What each
refusal means and what to do about it: `references/command-line.md`.

---

## Docker and Deployment Issues

### `docker compose up` fails immediately

1. **Docker daemon not running**: Start Docker Desktop or the Docker service.
2. **Port conflict**: Default ports are 3000 (frontend), 8000 (backend), 8765 (agent). Check if something else is using them: `lsof -i :8000` (Unix) or `netstat -an | findstr 8000` (Windows).
3. **Frontend submodule not initialized**: If using the full BESSER repo with Docker Compose, the frontend submodule must be cloned:
   ```bash
   git submodule update --init --recursive
   ```
4. **Missing `.env` file**: The frontend build expects a `.env` file at `besser/utilities/web_modeling_editor/frontend/packages/webapp/webpack/.env`. Create one if missing.

### `docker-compose` vs `docker compose`

For generated apps, run `docker compose up --build`.

Only the local deployment of the web editor's backend calls `docker-compose` (with a
hyphen). If you have the Compose plugin only, install the standalone
`docker-compose` binary. A shell alias does not help, since it is started from
Python.

### `ValueError: A different container is already running on port 8000`

The deployment service detected a port conflict. Stop the existing container:

```bash
docker ps  # find the container using port 8000
docker stop <container_id>
```

### Native dependencies fail in Docker

A slim Python base image has no system libraries for `psycopg2`, `pyodbc`, etc. Add
to your Dockerfile:

```dockerfile
RUN apt-get update && apt-get install -y libpq-dev gcc
```

---

## Model/Output Drift

When the generated code doesn't match what you expect from your model:

### New attribute not appearing in generated code

1. Is the attribute actually in the class? `print(my_class.attributes)`.
2. Is the class in the model? `print(model.get_classes())`.
3. Did you regenerate after adding the attribute?

### Association not generating a foreign key

1. Check multiplicities — the generator uses multiplicity to decide which side
   gets the foreign key.
2. Check that both classes are in `model.types` and the association is in
   `model.associations`.
3. For many-to-many, a separate join table is generated.

### Inheritance not reflected in generated code

1. Is the `Generalization` in `model.generalizations`?
2. Check the order: `Generalization(general=Parent, specific=Child)` — `general`
   is the parent, `specific` is the child.

### Enumeration values wrong in generated code

1. Check literal names: `print([lit.name for lit in my_enum.literals])`.
2. Give a default as the literal's name: `default_value="ACTIVE"`.

### My edits in generated code are gone

`generate()` overwrites. Restore them from version control, then use `regenerate()`,
or move them to `extensions.py` (besser-generators skill).

---

## Capturing Logs for Bug Reports

When filing a bug report, include:

1. **Python version**: `python --version`
2. **BESSER version**: `pip show besser`, or in a clone `setup.cfg` and the commit
3. **Full traceback**: Copy the complete error output
4. **Minimal model**: Reduce your model to the smallest example that reproduces the issue
5. **Generator used**: Which generator, with what options
6. **Environment**: OS, virtual environment type, Docker version if applicable

### Creating a Minimal Reproduction

```python
# minimal_repro.py
from besser.BUML.metamodel.structural import (
    DomainModel, Class, Property, BinaryAssociation,
    Multiplicity, StringType, IntegerType,
)
from besser.generators.sql_alchemy import SQLAlchemyGenerator

# Smallest model that triggers the bug
a = Class(name="A", attributes={Property(name="x", type=StringType)})
b = Class(name="B", attributes={Property(name="y", type=IntegerType)})
assoc = BinaryAssociation(name="a_b", ends={
    Property(name="a_end", type=a, multiplicity=Multiplicity(1, 1)),
    Property(name="b_end", type=b, multiplicity=Multiplicity(0, "*")),
})
model = DomainModel(name="repro", types={a, b}, associations={assoc})

# Validate first — validate() returns {"success": bool, "errors": [...], "warnings": [...]}
result = model.validate()
assert result["success"], result["errors"]

# Swap in whichever generator reproduces your bug
gen = SQLAlchemyGenerator(model=model, output_dir="./repro_output")
gen.generate(dbms="sqlite")
```

Run it: `python minimal_repro.py`. If it reproduces the bug, file it as an issue
at https://github.com/BESSER-PEARL/BESSER/issues with the script and the full
error output.

---

## Quick Diagnostic Commands

```bash
# Which BESSER, and does it have the besser command?
pip show besser
besser --version

# Check BESSER is importable
python -c "from besser.BUML.metamodel.structural import DomainModel; print('OK')"

# Check specific generator
python -c "from besser.generators.sql_alchemy import SQLAlchemyGenerator; print('OK')"

# Check OCL support
python -c "from importlib.metadata import version; print('bocl', version('bocl'))"

# Check Django
python -m django --version

# Check Docker
docker --version && docker compose version

# In a clone of the BESSER repo: run the library example, then the tests
python tests/BUML/metamodel/structural/library/library.py
python -m pytest tests/ -x --tb=short
```
