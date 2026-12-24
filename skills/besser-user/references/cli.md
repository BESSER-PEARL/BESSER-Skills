# The `besser` Command

How to work with BESSER from the command line: start a project, change a model in
place, generate, regenerate, test, run, draw, convert, push. Read this when `besser --version`
works, or when the user mentions the `besser` command or CLI.

## Table of contents

- [Is it there?](#is-it-there)
- [The loop](#the-loop)
- [What each command does](#what-each-command-does)
- [Change a class model](#change-a-class-model)
- [Screens, cards and charts](#screens-cards-and-charts)
- [Build a conversational agent](#build-a-conversational-agent)
- [State machines and the other kinds](#state-machines-and-the-other-kinds)
- [Run, draw, open, push](#run-draw-open-push)
- [Commands that call a language model](#commands-that-call-a-language-model)
- [besser.toml](#bessertoml)
- [Generate and regenerate without a project](#generate-and-regenerate-without-a-project)
- [Convert and import](#convert-and-import)
- [Output, exit status and safety](#output-exit-status-and-safety)
- [MCP server](#mcp-server)

## Is it there?

Check once per session:

```bash
besser --version
```

- **It prints a version**: use the command. It is the recommended way for a coding
  agent: short answers, no patch scripts, no reading of generated code.
- **`command not found`**: the installed BESSER may have no command yet. BESSER
  9.0.3 has none, and installing it again does not add one. Use the Python API: the
  rest of this skill works without the command.

In a virtual environment that is not activated, call `.venv/bin/besser`, or
`python -m besser` with that environment's Python. The script `besser-wme-backend`
is something else: it starts the web editor's backend.

## The loop

```bash
besser init shop && cd shop      # model.py, besser.toml, conftest.py, AGENTS.md, CLAUDE.md, .ignore
besser model batch - <<'EOF'     # replace the starter model with yours
remove Library
remove Book
remove Author
rename Library Shop
add-class Customer name:str email:str?
add-class Order total:float=0
add-association customer_orders customer:Customer[1] orders:Order[*]
EOF
besser apply                     # validate, build, run the tests: one line when all is well
besser info model.py             # the model and the API's routes, in a few hundred tokens
```

After every later change: `besser model ... && besser apply`.

Rules for the agent:

1. **Read `besser info model.py`, not `model.py`.** `--class Order` gives one class
   with its routes and the generated names your code imports.
2. **Change the model with `besser model`**, not with an editor or a script. It
   writes only a valid model, and one line says what changed.
3. **Do not open or edit generated code.** Hand-written code goes in
   `extensions.py` beside the generated backend (or `src/extensions.tsx` of a
   React frontend). See the **besser-generators** skill.
4. **Never use `--force` or `overwrite = true`** on code that holds edits: both
   discard them.
5. Follow the project's `AGENTS.md`. `besser guide` prints the same rules for the
   outputs of that project.

## What each command does

| Command | Use it to |
|---------|-----------|
| `besser init [folder] [--kind KIND]` | Set up a project: starter model, `besser.toml`, agent guide |
| `besser new FILE [--kind KIND]` | Write a starter model only; `besser new --list` names the kinds |
| `besser info MODEL [--class X]` | Read a model, its routes and the generators that take it |
| `besser model OPERATION ...` | Change any kind of model in a `.py` file in place |
| `besser apply` | Validate, build every output, run the tests |
| `besser build [NAME...]` | The same without the tests |
| `besser validate FILE... [--ocl] [--strict]` | Check models; `--ocl` also evaluates OCL on object models (`besser[ocl]`) |
| `besser generators` | List generator ids, the models each reads, their options |
| `besser generate ID MODEL -o DIR` | Run one generator into an empty folder |
| `besser regenerate ID MODEL -o DIR` | Bring generated code up to a changed model, keeping edits |
| `besser convert IN -o OUT` | B-UML `.py` to editor `.json` and back; import other notations |
| `besser run [OUTPUT] [--check]` | Start a generated application; `--check` only checks that it starts, `--chat` talks to an agent |
| `besser migrate [OUTPUT]` | Bring a backend's SQLite database up to the changed model, keeping its rows (`besser[migrate]`) |
| `besser view MODEL -o FILE` | Draw a model: `.mmd`, `.html` or `.svg` |
| `besser open MODEL` | Open a model in the web editor |
| `besser push OWNER/REPO [DIR]` | Commit a project and its model to GitHub (`besser[github]`) |
| `besser spec-driven run ...` | Build an app with a language model; costs money (`besser[agents]`) |
| `besser schema [TOPIC]` | Look up the B-UML classes of a kind, `operations`, `config`, `result` |
| `besser guide` | Print the rules for coding agents |
| `besser mcp` | Serve the commands as MCP tools (`besser[mcp]`) |

Use `besser schema KIND` before you write a model kind by hand for the first time.
It is read from the installed BESSER, so it always matches it.

## Change a class model

```bash
besser model add-class Invoice number:str total:float paid:bool=false
besser model add-attribute Customer "source:str?" score:int=0
besser model add-attribute Customer "code:str(12)" --unique
besser model set-enum Stage LEAD WON LOST
besser model add-attribute Customer stage:Stage=LEAD
besser model add-association billed "invoices:Invoice[*]" "client:Customer[1]"
besser model add-constraint Invoice "self.total >= 0" --name total_positive
besser model add-method Invoice "apply_discount(rate:float)" --code "def apply_discount(self, rate: float): self.total = self.total * (1 - rate)"
besser model rename Customer.source origin
besser model set-attribute Customer.score ":int?"
besser model set-multiplicity billed.client "[0..1]"
besser model remove Customer.origin
```

| Notation | Meaning |
|----------|---------|
| `name:type` | required attribute; types `str int float bool date datetime time timedelta any` or an enumeration |
| `name:type?` | optional |
| `name:type=value` | with a default |
| `role:Class[multiplicity]` | association end: `[1]` `[0..1]` `[*]` `[1..*]` `[n..m]` |

Quote a word that holds `?`, `*` or `[`: zsh, the shell of macOS, stops with `no
matches found` otherwise. The lines of a `batch` need no quotes for that.

- Also: `add-parent`, `remove-parent`, `set-abstract`, `--parent` and `--abstract`
  of `add-class`, `--composite` of `add-association` (the **first** end is the
  whole), `--read-only`, `--derived` and `--unique` (a duplicate is refused, 409) of
  `add-attribute`, and `add-association-class Line "orders:Order[*]" "items:Item[*]" price:float`
  for a link with attributes of its own (`besser info --class` shows how a request gives one). `besser schema
  operations` lists all of them.
- `add-constraint` says whether the generated backend enforces the rule. If not,
  write it in `extensions.py`.
- `rename` also changes the OCL constraints and the code of methods that use the
  name. `rename` and `remove` print the lines of your own code that still use it:
  change those.
- `rename Library Shop` renames the model itself when no class has that name, and
  with it the API's title and the database file.
- Several changes: `besser model batch -` with one operation per line on standard
  input. The file is written once, and only when every line applies.
- The file is the `model` of `besser.toml`, else `model.py`; `-f FILE` names
  another. Editor `.json` files cannot be edited: convert them first.

## Screens, cards and charts

For a file with a GUI model (`besser init --kind gui`, which builds a `web_app`):

```bash
besser model add-class Publisher name:str country:str --screen
besser model add-menu
besser model add-page Overview --main
besser model add-card Overview "Number of books" count:Book
besser model add-chart Overview "Publishers by country" count:Publisher --by country
besser model add-association published "publisher:Publisher[0..1]" "books:Book[*]"
besser model add-column Book publisher.name
```

A new attribute gets a column in the tables of its class by itself. Run
`npm install` once in the generated `frontend/`: from then on `besser apply` also
type-checks and builds it.

## Build a conversational agent

```bash
besser init --kind agent helpdesk && cd helpdesk
besser model batch - <<'EOF'
add-intent returns "How do I return a book?" "I want to give a book back" "Where do I bring it back?"
add-state returning --reply "Use the box at the entrance."
add-transition idle returning --intent returns
add-transition returning idle
EOF
besser info model.py
besser apply
```

A conversation is in one state. A message is matched to an intent, the state's
transition on that intent leads to the next state, and entering a state runs its
replies.

Each operation below follows `besser model`:

| You want | Operation |
|----------|-----------|
| More or other training sentences | `add-sentences returns "..."`, `set-sentences returns "..." "..."` |
| Go on when nothing matches | `add-transition idle advice --no-match` |
| Go on when a session variable fits | `add-transition ask adult --when "age >= 18"` |
| Go on when a file arrives | `add-transition idle reader --on-file application/pdf` |
| Replace, add to, empty what a state does | `set-reply`, `add-reply`, `remove-reply`; `--fallback` for when no transition matches |
| Buttons | `add-reply hours "More?" --as options --options Yes No` |
| Run Python | `add-reply hours --code "def note(session): session.set('asked', True)"` |
| An LLM | `add-llm gpt-4o-mini --provider openai`, then `add-reply advice "You are a librarian." --as llm` |
| An LLM that calls functions | `add-reasoning-state helper --prompt "..."`, `add-tool --code "def find_book(title: str): ..." --description "Find a book by its title."` |
| Answers from PDF files | `add-rag handbook`, then `add-reply advice --as rag --rag handbook` |
| Change an option in place | `set-option helper max_steps=12` |

Give an intent 3 to 5 different sentences. A transition without a trigger goes on
at once, and is then the only one of its state. When several transitions lead to
the same state, `remove-transition FROM TO` needs the trigger too, written as it was
added. `--when` is checked all the time, not at a message: let the state it leads to
wait for the user, or the agent goes round for ever (the command warns). `besser model add-agent NAME` adds
an agent to a file that has none.

The agent is generated into `agent/`. The only file there to edit is `config.yaml`
(API keys, ports, databases): never print or commit its keys. `agent/readme.txt`
says what the agent needs; `besser run --install` installs it.

Try the agent before you say that it works. This starts it, says the messages in one
conversation, prints the replies and stops it:

```bash
besser run --check --say "When are you open?" --say "Tell me a joke"
```

The check fails when the agent's code raises. `besser run agent --chat` is a
conversation in the terminal, for a person.

Say also something no intent covers. Without an LLM the intents are matched by
similarity, so an off-topic message can get a wrong answer: give such sentences an
intent of their own.

The command does not cover entities and intent parameters, Telegram, or GUIs in
the chat. Write those in the model file: see `agents.md`.

## State machines and the other kinds

`besser new FILE --kind KIND` writes a starter; `besser info FILE` lists the names the
operations take.

```bash
besser new order.py --kind state_machine
besser model -f order.py add-state refunded --final
besser model -f order.py add-transition paid refunded --event refund_sent
besser model -f order.py set-body paid --code "def send_invoice(session): pass"

besser new flow.py --kind bpmn
besser model -f flow.py add-element Task "Pack order" task_type=manual
besser model -f flow.py connect "Ship order" "Pack order"
besser model -f flow.py set-element "Pack order" task_type=user
besser model -f flow.py remove "Pack order"      # with its edges
```

`add-element`, `set-element`, `connect`, `rename` and `remove` work on object, bpmn,
feature, component, uml_deployment, deployment, kg, nn and quantum models. The class
names and options are those of `besser schema KIND`. A final state has no transition
out.

## Run, draw, open, push

```bash
besser run --check                    # starts the app on an empty database, asks for every class, stops it
besser run backend --install          # a .venv in the output, then the app until Ctrl-C
besser view model.py -o model.html    # .mmd is Mermaid text for a README; not for GUI models
besser open model.py --json           # a link, or a MODEL.editor.json to import in the editor
besser push ana/shop backend --dry-run
besser push ana/shop backend -m "Add the invoices"    # a commit message of your own
```

- `besser run` without `--check` does not end by itself: start it in the
  background. The generated code runs with the user's permissions.
- After a model change, a database made by the earlier model may no longer fit.
  `besser run` names the file. Stop the app, then `besser migrate --dry-run` and
  `besser migrate`: it keeps the rows, makes a backup, and asks what it cannot know
  (`--rename Customer.mail=email`). Ask the user before you delete the file instead.
- `besser push` writes to GitHub. Do it only when the user asked for it, and show
  `--dry-run` first. `--create` makes a private repository; `--public` a public one.
  It stops when it finds a token or password: remove the secret, do not reach for
  `--send-anyway`.

## Commands that call a language model

Two commands send data to a language model, with the user's key and at the user's cost:
`besser spec-driven run --model model.py --spec "..." -o app` and `besser convert
diagram.png -o model.py --from image`. **Run them only when the user asked for it.**
You are a coding agent: write the model from the picture or the specification
yourself, and use `besser model` and `besser apply`.

## besser.toml

```toml
model = "model.py"
test = "python -m pytest -q"     # what 'besser apply' runs after the build

[output.backend]
generator = "backend"            # an id of 'besser generators'
dir = "backend"
options = { tests = true, uniform_responses = true }

[output.db]
generator = "sql"
dir = "db"
options = { sql_dialect = "postgresql" }
```

One `[output.NAME]` table per output. `besser init` turns on `tests` (the generated
tests of the API) and `uniform_responses` (`POST` and `PUT` answer what `GET`
answers). A `[generator.NAME]` table makes a generator of your own usable.
`besser schema config` prints an example of every key.

## Generate and regenerate without a project

```bash
besser generate sqlalchemy model.py -o out --option dbms=postgresql
besser regenerate sqlalchemy model.py -o out --option dbms=postgresql --dry-run
besser regenerate sqlalchemy model.py -o out --option dbms=postgresql
```

Pass the same `--option`s every time. `--use NAME` picks the model when the file
holds several of a kind. Merging your edits needs `pip install "besser[regen]"`.
What `regenerate` does with edits and conflicts: the **besser-generators** skill.

## Convert and import

```bash
besser convert model.py -o model.json            # open it in the web editor
besser convert model.json -o model.py
besser convert library.plantuml -o library.py
besser convert author.csv book.csv -o books.py   # a class per file
besser convert src/ -o model.py --from code      # SQLAlchemy, Django, Pydantic, dataclasses
besser convert ontology.ttl -o model.py --class-diagram
besser convert model.py -o model.puml            # a class diagram as PlantUML
besser convert graph.py -o graph.ttl             # a knowledge graph as RDF
```

The output file is overwritten. Run `besser validate` on what you imported. Keep
the `.py` file as the source: the editor's format does not hold everything, and
`convert` warns about what is lost.

## Output, exit status and safety

- Off a terminal the output is already short: do not add `--json` or `--quiet`.
  `--json` prints one object for a program (`besser schema result`).
- Exit status **0**: done. **1**: it ran and failed (model errors, a conflict,
  failing tests). **2**: it could not run (bad arguments, a file that does not
  load, a folder it refuses).
- **A `.py` model is executed when it is loaded**, by every command that reads it.
  Only pass files you trust. An editor `.json` is read as data. `besser validate
  DIR` skips the `.py` files it finds unless you pass `--exec-py`.

Refusals and what to do about them: the **besser-troubleshooting** skill.

## MCP server

For an agent without a shell:

```bash
pip install "besser[mcp]"
claude mcp add besser -- besser mcp --root .
```

The tools read and write only under `--root`, and load only editor `.json` models
unless the server is started with `--exec-py`. The `model` tool needs `--exec-py`,
since it edits `.py` files, and refuses operations whose code would run when the
model loads. There is no `build`, `apply`, `run`, `push` or `spec-driven` tool. With a shell,
prefer the commands.
