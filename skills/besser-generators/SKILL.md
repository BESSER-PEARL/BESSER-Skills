---
name: besser-generators
description: >
  Operational reference for BESSER code generators — covers per-generator
  options, generated file layout, regeneration/overwrite behavior, safe
  customization patterns, template overrides, and debugging generation
  failures. Use this skill whenever the user is configuring or running a
  BESSER generator (PythonGenerator, PydanticGenerator, SQLAlchemyGenerator,
  SQLGenerator, BackendGenerator, RESTAPIGenerator, DjangoGenerator,
  WebAppGenerator, ReactGenerator, BAFGenerator, QiskitGenerator,
  JSONSchemaGenerator, JSONObjectGenerator, RDFGenerator, SupabaseGenerator,
  TerraformGenerator, PytorchGenerator, TFGenerator, FlutterGenerator,
  JavaGenerator, SpringBackendGenerator, TestCaseGenerator, BPMNGenerator,
  DockerComposeGenerator, AlloyGenerator, TimeSeriesForecasterGenerator) or
  `besser generate` / `besser regenerate`, wondering "where does the
  output go", "will my edits survive regeneration", "how do I add custom
  endpoints to a generated FastAPI app", or "how do I switch the database
  dialect". Trigger on questions about generator parameters (`http_methods`,
  `nested_creations`, `dbms`, `containerization`, `backend_type`, `shots`,
  `generation_mode`), generated file paths, template overrides, or how to
  extend generated code without losing edits across regeneration cycles.
  Prefer this skill over besser-user when the question is about a specific
  generator's behavior rather than how to build a model.
license: Apache-2.0
compatibility:
  - claude-code
  - cursor
  - cline
  - windsurf
  - copilot
metadata:
  author: BESSER-PEARL
  version: "0.3.1"
  repository: https://github.com/BESSER-PEARL/BESSER-Skills
---

# BESSER Generator Operations

Every BESSER generator implements the same shape:

```python
class GeneratorInterface(ABC):
    def __init__(self, model, output_dir=None): ...
    def generate(self): ...      # writes the output, overwriting it
    def regenerate(self): ...    # merges a model change into edited output
```

With the `besser` command (check once with `besser --version`; the **besser-user**
skill's `references/cli.md` has the details), the same generators run as `besser
generate ID model.py -o DIR` and `besser regenerate ID model.py -o DIR`. `besser
generators` lists the ids and their options.

If `output_dir` is omitted, output goes to `<cwd>/output/`. The directory
is created automatically (`os.makedirs(..., exist_ok=True)`).

**`generate()` overwrites; `regenerate()` merges.** The model is the source of
truth: change it, then generate again. See "Keeping edits" below for which of the
two to call. Once you have generated, the **besser-user** skill's "Verification
checklist" covers what to check next.

**Generate the baseline, then build on top.** The point of these generators is
that you *don't* hand-write the boilerplate. Spend your effort only where the work
is actually custom, and put it in *separate* files. Often the generated code is all
you need; when it isn't, the "Safe customization" patterns below are how you build
on top without fighting regeneration.

**The same model gives the same files on every run** of one BESSER version, so a
diff between two runs shows what the model change did. Exceptions: Supabase (a
timestamp in the file name), Flutter and Terraform (the order can change), an LLM
step (agent personalization), and Django's `SECRET_KEY` in a new folder. Another
BESSER version can write different code for the same model.

**An invalid model is refused.** The Python generators raise
`InvalidIdentifierError` for a name that is not an identifier, and
`InvalidDefaultValueError` for a default that does not fit its type. Call
`model.validate()` first.

---

## Generator picker

Per-generator detail (inputs, outputs, options, templates, gotchas) lives in
`references/`. Find your target, then read the listed reference:

| Want | Generator | Reference |
|------|-----------|-----------|
| Python data classes | `PythonGenerator` | `python-and-data.md` |
| Java classes | `JavaGenerator` | `python-and-data.md` |
| Pydantic models (with optional OCL→validator) | `PydanticGenerator` | `python-and-data.md` |
| JSON Schema (regular or NGSI-LD) | `JSONSchemaGenerator` | `python-and-data.md` |
| JSON data from an ObjectModel (instances) | `JSONObjectGenerator` | `python-and-data.md` |
| RDF Turtle vocabulary | `RDFGenerator` | `python-and-data.md` |
| SQLAlchemy ORM | `SQLAlchemyGenerator` | `persistence.md` |
| Raw SQL DDL | `SQLGenerator` | `persistence.md` |
| Supabase (Postgres + RLS) schema | `SupabaseGenerator` | `persistence.md` |
| FastAPI + ORM + Pydantic stack | `BackendGenerator` | `api-and-web.md` |
| Standalone REST API | `RESTAPIGenerator` | `api-and-web.md` |
| Django project | `DjangoGenerator` | `api-and-web.md` |
| Full-stack web app (React + FastAPI + Docker) | `WebAppGenerator` | `api-and-web.md` |
| Flutter mobile app (deprecated) | `FlutterGenerator` | `api-and-web.md` |
| Spring Boot backend (Java) | `SpringBackendGenerator` | `api-and-web.md` |
| pytest + Hypothesis tests of the Python classes | `TestCaseGenerator` | `python-and-data.md` |
| Alloy specification, to check a model and its OCL | `AlloyGenerator` | `python-and-data.md` |
| Conversational agent / chatbot | `BAFGenerator` | `agents-and-other.md` |
| Quantum circuit | `QiskitGenerator` | `agents-and-other.md` |
| Terraform infrastructure | `TerraformGenerator` | `agents-and-other.md` |
| Docker Compose file from a UML deployment diagram | `DockerComposeGenerator` | `agents-and-other.md` |
| BPMN 2.0 XML | `BPMNGenerator` | `agents-and-other.md` |
| PyTorch / TensorFlow neural net | `PytorchGenerator` / `TFGenerator` | `agents-and-other.md` |
| Time-series forecaster (PyTorch) | `TimeSeriesForecasterGenerator` | `agents-and-other.md` |

Not generating, but stuck?
- A generator runs but produces wrong or empty output → `references/debugging.md`.
- Installation / import errors (not generation itself) → the **besser-troubleshooting** skill.

## Output locations

By default a generator writes to `<cwd>/output/` and produces the single
file documented in its reference. The exceptions worth memorizing:

- **`BackendGenerator`** → defaults to `./output_backend/` (not `./output/`); emits a package, not a single module: `main_api.py` (app setup only), `database.py`, `bal_stdlib.py`, `routers/<class>.py` per class, `pydantic_classes.py`, `sql_alchemy.py`, and the API's contract as `API.md` and `api_contract.json`.
- **`WebAppGenerator`** → `output_dir` must be specified; emits `frontend/`, `backend/`, `docker-compose.yml`.
- **`DjangoGenerator`** → creates a project folder inside `output_dir` (`output/myproject/myapp/models.py`, …), or in the CWD when `output_dir` is omitted.
- **`SupabaseGenerator`** → timestamped filename, so every run creates a *new* file and never overwrites.

For the exact output filename of any other generator, see its row in the
relevant `references/` file.

---

## Keeping edits

| Situation | Do |
|-----------|-----|
| Nobody edits the output | `generate()` every time |
| Someone will edit it | `regenerate()` from the first run on |
| It was generated with `generate()` and then edited | `regenerate(adopt=True)` once with the **old** model, then `regenerate()` with the new one |

```python
from besser.generators.java_classes import JavaGenerator

JavaGenerator(model=my_model, output_dir="app").regenerate()      # first run
# ... edit files in app/, change the model ...
report = JavaGenerator(model=my_model, output_dir="app").regenerate()
print(report.merged, report.conflicted)
```

`regenerate()` compares what it generated last time (recorded in
`.besser_generated.json`: commit that file), the files as they are now, and the new
output. Untouched files are rewritten, edited ones are merged.

- **Conflict**: your edit and the model changed the same lines. The file gets
  `<<<<<<< your edit` ... `>>>>>>> generated from your model` markers and is listed
  in `report.conflicted`. Remove the markers, keeping what is right, then run it
  again. Until then it refuses to run (`ConflictsPendingError`).
- A clean merge can still break: an edit may use an attribute the model dropped.
  Run the tests.
- A renamed class leaves the old file, with your edits, and writes a new one. Move
  the edits by hand.
- It needs an explicit `output_dir` and, as soon as there is something to merge,
  `pip install "besser[regen]"`.
- Pass options to the constructor, also `dbms=` of `SQLAlchemyGenerator`.
- One folder per generator.
- Supabase, Flutter, Terraform, Docker Compose and Alloy do not take part
  (`NotRecordableError`). The agent generator does not in BESSER 9.0.1. Where the
  `besser` command exists, the list at the end of `besser generators` says who
  does.

**With the command**: `besser apply` does this for every output of `besser.toml`.
For one folder, `besser regenerate ID model.py -o DIR`; add `--dry-run` to see what
would change, and `--adopt` once for a folder that has no record. A conflict is
exit status 1. Never use `--force`: it discards the edits.

---

## Safe customization patterns

Prefer these to editing a generated file, even with `regenerate()`: code in a file
of your own never meets a conflict.

### 1. Generator options (try this first)

Many "I need to tweak the output" requests are already covered by
parameters:

- `SQLAlchemyGenerator(model, dbms="postgresql")` — switch dialect
- `BackendGenerator(http_methods=["GET", "POST"])` — limit endpoints
- `BackendGenerator(nested_creations=True)` — allow nested creates
- `BackendGenerator(tests=True)` — write tests of the API too
- `BackendGenerator(uniform_responses=True)` — `POST` and `PUT` answer what `GET` answers
- `DjangoGenerator(containerization=True)` — add Docker support
- `QiskitGenerator(backend_type="ibm_quantum", shots=2048)`
- `BAFGenerator(generation_mode=GenerationMode.CODE_ONLY)`

### 2. `extensions.py` of a generated backend

`main_api.py` loads a file named `extensions.py` beside it. No generator writes or
changes that file. Put endpoints, middleware, authentication and business rules
there:

```python
# extensions.py — YOUR CODE, beside main_api.py
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy import event
from sqlalchemy.orm import Session

from database import get_db
from sql_alchemy import Book

router = APIRouter(prefix="/custom", tags=["Custom"])


@router.get("/long-books/")
def long_books(min_pages: int = 500, db: Session = Depends(get_db)):
    return [book.title for book in db.query(Book).filter(Book.pages >= min_pages)]


@event.listens_for(Book, "before_insert")
@event.listens_for(Book, "before_update")
def no_empty_book(mapper, connection, book):
    if book.pages == 0:
        raise HTTPException(status_code=422, detail="A book has pages")


def setup(app):                      # called after the generated routes are added
    app.include_router(router)
```

Define `before_routers(app)` instead of `setup(app)` for a route that must win over
a generated one with the same path. At startup the app logs a warning for a route of
yours that can never be reached.

A generated React frontend has the same for pages, menu links, columns and row
actions: `frontend/src/extensions.tsx` (in a `ReactGenerator` output,
`src/extensions.tsx`). See `references/api-and-web.md`.

### 3. Separate files that import the generated code

For every other generator, keep your code outside the output folder, or in files
the generator does not write, and import the generated module:

```python
# custom_queries.py — safe from regeneration
# The generated sql_alchemy.py exposes `Base` and `engine` (not a Session);
# create the Session yourself from SQLAlchemy.
from sqlalchemy.orm import Session
from sql_alchemy import Book, engine

def titles_with_more_pages_than(pages: int):
    with Session(engine) as session:
        return [book.title for book in session.query(Book).filter(Book.pages > pages)]
```

### 4. Methods in the model

Often the cleanest fix: give a class a method with an implementation, and
`BackendGenerator` writes a REST endpoint for it. The logic stays in the model,
where regeneration cannot touch it.

```python
from besser.BUML.metamodel.structural import (
    IntegerType, Method, MethodImplementationType, Parameter, StringType,
)

# On one object: the first parameter is `self`.
#   POST /book/{book_id}/methods/add_pages/   {"params": {"count": 20}}
add_pages = Method(
    name="add_pages",
    parameters=[Parameter(name="count", type=IntegerType)],
    implementation_type=MethodImplementationType.CODE,
    code="def add_pages(self, count: int):\n    self.pages += count\n",
)
# On the class: the first parameter is `database`, the SQLAlchemy session.
#   POST /book/methods/search_by_title/       {"params": {"keyword": "dune"}}
search = Method(
    name="search_by_title",
    parameters=[Parameter(name="keyword", type=StringType)],
    type=StringType,
    implementation_type=MethodImplementationType.CODE,
    code=(
        "def search_by_title(database, keyword: str):\n"
        "    return database.query(Book).filter(Book.title.contains(keyword)).all()\n"
    ),
)
book.add_method(add_pages)
book.add_method(search)
```

- `code` is the **whole function**, `def` line included. `parameters` lists what the
  client sends, without `self` and `database`.
- Changes to `self` are saved.
- `CODE` is Python. `BAL` is BESSER Action Language, another syntax
  (`def restock(qty: int) -> nothing { this.stock = this.stock + qty; }`): Python
  code marked as `BAL` fails at generation.
- A method without an implementation gets an endpoint that answers `501`.
- A method may not share its name with an attribute or an association end of the
  class: the model does not validate.

### 5. Template overrides (advanced)

Copy a generator's template, edit it, and point the generator at your
copy. Templates live in `besser/generators/{name}/templates/`. Powerful,
but BESSER updates won't propagate to your overrides — use sparingly. No
generator has a parameter for it: subclass the generator and override
`generate()`.

### 6. Git-based patch workflow (small repeatable edits)

```bash
git diff output/ > my_customizations.patch          # save once
cd output && git apply ../my_customizations.patch   # reapply after each generate
```

Works for small, stable changes. For larger customizations, prefer #2 or #4.

### What NOT to do

- **Don't edit generated files directly** as your primary workflow. `generate()`
  overwrites them, and `regenerate()` may leave you a conflict.
- **Don't fork a generator** to add one small feature. Generator options
  or template overrides almost always suffice.
- **Don't mix generated and hand-written code in the same file.**
  Separation keeps your code safe across regeneration cycles.

---

## Composite generator architecture

Several generators orchestrate sub-generators (e.g. `WebAppGenerator` drives
`ReactGenerator` + `BackendGenerator` + optional `BAFGenerator`;
`BackendGenerator` drives `RESTAPIGenerator` + `PydanticGenerator` +
`SQLAlchemyGenerator`; `SQLGenerator` drives `SQLAlchemyGenerator` in a
subprocess). When debugging, trace which sub-generator is actually failing —
the error rarely lives in the wrapper. The full tree and per-symptom recipes
are in `references/debugging.md`.

---

## Where generators are registered

BESSER keeps one list of its generators, `besser/generators/registry.py`. The web
editor's "Generate" menu, the Spec-Driven Agent and the `besser` command read it.
To add one, see the **besser-dev** skill's `references/adding-a-generator.md`.

`besser.generators.runner.run_generator(id, models, output_dir, options)` runs any of
them by id, for example `run_generator("sqlalchemy", {"domain": model}, "out",
{"dbms": "postgresql"})`, and returns the files it wrote.
