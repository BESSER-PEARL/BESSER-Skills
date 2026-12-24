# Changing the `besser` Command

Where the command's code lives and how to add to it. The command is in the BESSER
source tree only where `besser/cli/` exists: look there first. Without that folder,
your checkout has no `besser` command, and this file does not apply.

## Where things are

| File in `besser/cli/` | Holds |
|-----------------------|-------|
| `main.py` | The argument parser and the exit status |
| `commands.py` | One function per command |
| `run_command.py`, `view_command.py`, `open_command.py`, `push_command.py`, `migrate_command.py`, `spec_driven_command.py` | One command each: `add_parser` and `run`, listed in `main._COMMAND_MODULES` |
| `processes.py`, `agent_chat.py` | Starting and stopping what a command runs; the conversation with an agent |
| `files.py` | `write_file` (in one step) and `locked` (one command at a time on a file): write a user's file with them |
| `operations.py` | `EDITORS`: for each model kind, its editor and its `besser model` operations |
| `model_edit.py` | Operations on a class diagram or a GUI model: `DOMAIN_OPERATIONS`, `ModelEditor` |
| `agent_edit.py` | Operations on a conversational agent: `AGENT_OPERATIONS`, `AgentEditor` |
| `state_machine_edit.py` | Operations on a state machine |
| `element_edit.py` | One set of operations for the nine other kinds, read from the metamodel |
| `loading.py`, `importing.py` | Model file → B-UML models; the other notations `convert` reads |
| `summary.py`, `agent_text.py` | What `info` prints |
| `schema.py` | What `schema` prints; `COMMAND_KEYS` is the documented `--json` shape |
| `agent_files.py`, `kind_guide.py` | The guide written to `AGENTS.md` (of a project without a web app: `kind_guide.py`), and `.ignore` |
| `config.py` | `besser.toml` |
| `mcp_server.py` | `besser mcp` |
| `starters/` | The model `besser new` writes, one file per kind |
| `output.py` | `Result`: the text and `--json` output |

`commands.py` runs generators through `besser.generators.runner`, the same function
the web editor uses. **A registered generator needs no code here**: it appears in
`besser generators`, with the options of its registry entry.

A new command gets a module of its own, as `view_command.py` has.

Tests are in `tests/cli/`. The `besser` fixture runs the command, in the test's own
process where it can, never a `besser` found on `PATH`. The documentation
is `docs/source/cli.rst`, with a page per larger command in `docs/source/cli/`.

## Add an operation to `besser model`

1. **Write the function** in `model_edit.py` (or `agent_edit.py`). It takes the
   editor and the operation's arguments by name, and returns an `Edited`: the new
   text, the one-line summary, a check that the reloaded model holds the change, and
   warnings. Use the editor's methods, which find each element in the file and change
   only its characters. Never rewrite the file. Raise `EditError` with a message that
   names the element and the way out. `set_abstract` is a short one to copy.
2. **Register it** in `DOMAIN_OPERATIONS` (or `AGENT_OPERATIONS`), as
   `"name": ("what it does: ARGUMENTS", function)`, and give its arguments in
   the table of `main.py` that holds the other operations. `besser schema
   operations`, `batch` and the MCP tool follow from these two.
3. **Keep the checks**: after every operation the new text is loaded and validated,
   and written only when the model has no new error. Do not bypass it.
4. **Test it** in `tests/cli/test_model_edit.py`, `test_model_gui.py` or
   `test_model_agent.py`: the changed file, the line printed, that the rest of the
   file is unchanged byte for byte, and a refusal (exit status 2, file untouched).
5. **Document it** in the table of `docs/source/cli.rst`. If agents should use it
   often, add it to the guide in `agent_files.py`. That text is read in every session,
   so keep it to a line.

## Rules

- Exit status: 0 done, 1 ran and failed, 2 could not run.
- One summary line on success. No question to the user, no colour, no progress.
- An error says which file, element and line, and what to run instead.
- `--json` output follows the schema in `schema.py`. Add keys; do not rename them.
- Only `spec-driven run` and `convert --from image` call a language model, with the
  user's key. Neither is offered over MCP. Nothing else contacts a service unless
  its help says so (`push`, `open`).
- `besser/cli/` is the top import layer: nothing imports it.
