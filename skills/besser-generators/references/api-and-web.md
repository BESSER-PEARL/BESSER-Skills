# API and Web generators

Reference for generators that produce HTTP services or full UIs. Read this
when the user is running `BackendGenerator`, `RESTAPIGenerator`,
`DjangoGenerator`, `SpringBackendGenerator`, `WebAppGenerator`,
`ReactGenerator`, or `FlutterGenerator`.

## BackendGenerator

```python
from besser.generators.backend import BackendGenerator
gen = BackendGenerator(model=domain_model, output_dir="./output_backend")
gen.generate()
```

| Aspect | Detail |
|--------|--------|
| Input | `DomainModel` |
| Output | A package, not a single module (see below) |
| Default `output_dir` | `./output_backend/` (note: not the usual `./output/`) |
| Options | `http_methods` (default: GET/POST/PUT/DELETE), `nested_creations`, `tests`, `uniform_responses`, `api_title`, `api_description`, `api_version`, `port`, `docker_image=True` for a Dockerfile (with `docker_config_path`, it also builds and pushes the image: `besser[docker]`) |
| Key behavior | Composite generator — orchestrates `RESTAPIGenerator` + `PydanticGenerator` + `SQLAlchemyGenerator`. |

The API is split per class rather than written into one module:

```
output_backend/
  main_api.py          # app setup and include_router() calls only
  database.py          # engine, SessionLocal, the get_db dependency
  bal_stdlib.py        # helpers the generated method bodies call
  routers/
    __init__.py
    <class>.py         # one per class: its endpoints and method handlers
  pydantic_classes.py
  sql_alchemy.py
  requirements.txt
  API.md               # every route, body and answer: read this instead of the code
  api_contract.json    # the same as data
  tests/               # only with tests=True
  extensions.py        # only if YOU write it: see SKILL.md, "Safe customization"
```

Run it with `python main_api.py` (it reads `PORT`) in that folder. Data goes to
`data/<model name>.db`, or to `DATABASE_URL`.

**What the API does with the model**

- Routes of a class `Book` start with `/book/`. An association end is sent by its
  name (`"author": 3`, `"books": [1, 2]`); an object comes back with `<end>_id`
  per to-one end. `API.md` has the exact shapes.
- `POST` and `PUT` answer a bare object for a class without a to-many end, and
  `{"book": {...}, ...}` for one with it. So adding an association can change an
  answer. `uniform_responses=True` always answers `{"book": {...}}`: use it for a
  new project.
- A value that breaks a rule of the model answers `422`; a duplicate unique value
  and a delete that others depend on answer `409`. Which OCL rules are enforced:
  the **besser-user** skill's `references/ocl.md`.
- Deleting a whole deletes its parts (composition).
- No answer ever carries a password field, and `PUT` does not change one. Change a
  password through a route of your own in `extensions.py`.
- It allows any origin, without cookies. To send cookies, list your origins in
  `main_api.py` and set `allow_credentials=True`.

**Generated tests.** `tests=True` writes a CRUD test per class, a `client` fixture
on an empty database, and a `make("Book")` fixture that creates a valid object with
everything it requires. Put your own tests in `tests/`, in files of your own, and
run `python -m pytest` (needs `pytest`, `fastapi`, `httpx`).

After a model change, an old SQLite file no longer fits: the app answers `500` and
says which column is missing. `besser migrate`
(`besser[migrate]`) changes it and keeps the rows; delete the file only when they do not matter.

**Where to look for what.** `main_api.py` still defines `app`, so
`from main_api import app` and `uvicorn main_api:app` are unchanged. But an
endpoint body lives in `routers/<class>.py`, and the SQLAlchemy session comes
from the `get_db` dependency in `database.py` — those are the files to read when
you need to know what is in scope inside a handler.

To limit endpoints:

```python
BackendGenerator(model=m, output_dir="./out", http_methods=["GET", "POST"])
```

An invalid method name is left out. `RESTAPIGenerator` logs a warning for it,
`BackendGenerator` does not, so check the spelling.

## RESTAPIGenerator

```python
from besser.generators.rest_api import RESTAPIGenerator
gen = RESTAPIGenerator(model=domain_model, output_dir="./output")
gen.generate()
```

| Aspect | Detail |
|--------|--------|
| Input | `DomainModel` |
| Output | Standalone mode: `rest_api.py` + `pydantic_classes.py` + `requirements.txt`. Backend mode: the same per-class package `BackendGenerator` emits — `main_api.py`, `database.py`, `bal_stdlib.py`, `routers/<class>.py` — plus `requirements.txt` |
| Options | `http_methods`, `nested_creations`, `backend=True` (used internally by `BackendGenerator`), `port` |

Use `BackendGenerator` for the typical "FastAPI + ORM + Pydantic" stack;
use `RESTAPIGenerator` directly only if you want a thinner output.

## DjangoGenerator

Needs `pip install "besser[django]"`.

```python
from besser.generators.django import DjangoGenerator
gen = DjangoGenerator(
    model=domain_model,
    project_name="myproject",
    app_name="myapp",
    output_dir="./output",
    gui_model=None,           # optional GUIModel for HTML templates
    containerization=False,   # True adds docker-compose.yml + Dockerfile
)
gen.generate()
```

| Aspect | Detail |
|--------|--------|
| Input | `DomainModel` (required) + `GUIModel` (optional) |
| Output | Django project `<output_dir>/<project_name>/` with `models.py`, `admin.py`, `settings.py`, `requirements.txt`. With a `gui_model` also `urls.py`, `views.py`, `forms.py` and HTML templates (the BESSER docs call this variant deprecated) |
| Key behavior | Runs Django's `startproject` and `startapp` in a subprocess, then fills in the files. |
| Error | Failures are raised: `RuntimeError` when Django is missing, `CalledProcessError` for an invalid project name. A non-empty target folder without `manage.py` is refused. |
| Warning | Logs `No main page found.` if the GUIModel has no main page; generation continues. |

## WebAppGenerator

```python
from besser.generators.web_app import WebAppGenerator
gen = WebAppGenerator(
    model=domain_model,
    gui_model=gui_model,    # required
    output_dir="./webapp",
    agent_models=None,      # optional list of Agents for embedded chatbots
    agent_configs=None,     # optional matching list of configs
)
gen.generate()
```

`agent_model` and `agent_config` (singular) still work but are a deprecated
back-compat shim for the one-agent case; use the list forms. With more than one
agent, each subsequent agent's ports increment from the first — WebSocket from
8765, HTTP from 5000.

| Aspect | Detail |
|--------|--------|
| Input | `DomainModel` + `GUIModel` (both required), optional `Agent`s |
| Output | `frontend/` (React/Vite), `backend/` (FastAPI, as `BackendGenerator` writes it), optional `agents/<name>/`, `docker-compose.yml`, Dockerfiles |
| Options | `tests`, `uniform_responses` (passed to the backend), `app_name`, `built_with_besser=False` to leave out the footer link |
| Default ports | Frontend 3000, backend 8000, agent WS 8765, agent HTTP 5000 |
| Key behavior | Composite — orchestrates `ReactGenerator` + `BackendGenerator` + optional `BAFGenerator`, then emits Docker orchestration. |
| Run | `cd webapp && docker compose up --build` |
| Pitfall | `gui_model=None` raises `AttributeError: 'NoneType' object has no attribute 'modules'`, and a missing `output_dir` raises `TypeError`. Supply both. |

## ReactGenerator

*Used internally by `WebAppGenerator`; call it directly for a frontend without a
backend: `from besser.generators.react import ReactGenerator`.*

| Aspect | Detail |
|--------|--------|
| Input | `DomainModel` + `GUIModel` |
| Output | A full React/Vite project, with a typed client of the backend in `src/api/generated/` |
| Key behavior | Uses non-standard Jinja delimiters (`[[`/`]]` instead of `{{`/`}}`) to avoid clashing with JSX braces |
| Gotcha | Raw `[[ ]]` markers in generated files mean template rendering failed silently — check the console for Jinja errors |

**Your own UI code** goes in `src/extensions.tsx` (`frontend/src/extensions.tsx` in a
web app). No generator writes or changes that file. Every export is optional:

```tsx
import React from "react";
import type { Extensions } from "./extensions.runtime";

const Stats: React.FC = () => <h1>Statistics</h1>;

export const routes: Extensions["routes"] = [{ path: "/stats", element: <Stats /> }];
export const menuLinks: Extensions["menuLinks"] = [{ label: "Stats", to: "/stats" }];
export const columns: Extensions["columns"] = {        // by class name
  Book: [{ label: "Long read", render: (row) => (row.pages > 300 ? "yes" : "no") }],
};
```

`tableLinks` and `rowActions` add links above a table and buttons to its rows, by
class name. `pageSections` adds content at the end of a page, by the name of its file
in `src/pages`. Call the API with the generated `bookApi` objects and `apiRequest`
from `./api/generated/client`.

## SpringBackendGenerator

```python
from besser.generators.spring import SpringBackendGenerator
gen = SpringBackendGenerator(
    model=domain_model,
    output_dir="./spring",
    app_name="LibraryApplication",        # main class
    package_name="com.example.library",
)
gen.generate()
```

| Aspect | Detail |
|--------|--------|
| Input | `DomainModel` |
| Output | Maven project with wrapper: JPA entities, Spring Data repositories, services, REST controllers under `/api/<class>`, JUnit 5 controller tests, `.http` request files |
| Options | `spring_boot_version` (default `"3.4.4"`), `java_version` (`"21"`), `group_id`, `description` |
| Run | `cd spring && ./mvnw test` (needs a JDK) |
| Methods | A state machine becomes a state enum and a switch. Python and BAL bodies are not translated: the method throws `UnsupportedOperationException`, and `GENERATION_WARNINGS.md` lists it |
| Gotcha | OCL invariants and value ranges are not enforced |

## FlutterGenerator

**Deprecated** in the BESSER docs.

```python
from besser.generators.flutter import FlutterGenerator
# main_page is REQUIRED — a Screen from your GUIModel.
gen = FlutterGenerator(
    model=domain_model, gui_model=gui, main_page=main_screen, output_dir="./mobile",
)
gen.generate()
```

| Aspect | Detail |
|--------|--------|
| Input | `DomainModel` + `GUIModel` + `main_page` (a required `Screen` from the GUI model); optional `module` |
| Output | `main.dart`, `sql_helper.dart`, `pubspec.yaml` |
| Note | Registered in the web editor's `SUPPORTED_GENERATORS` (key `flutter`); also usable via the Python API. |
