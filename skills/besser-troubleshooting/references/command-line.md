# Errors and Refusals of the `besser` Command

Read this when a `besser ...` command fails. It applies only where `besser
--version` works; for `command not found`, see SKILL.md. How to use the command: the
besser-user skill's `references/cli.md`.

## Exit status

| Exit status | Meaning |
|-------------|---------|
| 0 | Done |
| 1 | It ran and failed: model errors, a generator that failed, a merge conflict, failing tests, a change that would make the model invalid (the file is unchanged) |
| 2 | It could not run: bad arguments, a file that does not load, a folder it refuses, a change that does not apply (nothing is written) |

## Messages

| Message | Do |
|---------|-----|
| `out holds generated code and the record of it` or `is not empty and generating overwrites what is there` | Run the `besser regenerate` command it prints. `--force` discards edits |
| `holds generated files ... but no .besser_generated.json` | Run it once with `--adopt` and the model those files came from, then without |
| `your edit and the model changed the same lines` | Resolve the `<<<<<<< your edit` markers, then run it again |
| `still holds the conflict markers of the last regenerate` | Same: remove the markers first |
| `needs pygit2` | `pip install "besser[regen]"` |
| `holds 2 domain models ... name it with --use NAME` | Pass `--use` with a name that `besser info` lists |
| `the 'react' generator reads a gui model and model.py holds none` | Add a GUI model (`besser new gui.py --kind gui` shows one), or pick another generator |
| `unknown generator` | `besser generators` lists the ids (`backend`, not `BackendGenerator`) |
| `no B-UML model found` | Bind the model to a top-level name of the file. A `if __name__ == "__main__":` block does not run |
| `line N: ...Error` while loading | The `.py` model is executed: fix that line |
| `model.py not changed: the change makes the model invalid` | The line above says why |
| `is not a type` | Use `str int float bool date datetime time timedelta any` or an enumeration. For a class, use `add-association` |
| `OCL constraint ... does not parse` | Use the names `besser info` prints |
| `this rename was made already` | It was renamed before: go on |
| `port 8000 is already in use` | `besser run --port N`, or stop what listens there |
| `was made from an earlier version of the model` after `besser run` | The database file no longer fits. It holds the user's data: ask before deleting it |
| `needs packages that are not installed` | Run the `pip install` line it prints |
| `push` stops on a password or token | Move the value to `.env`, which is never sent. `--send-anyway FILE` only for a value that is no secret |
| `tests: none collected` | Not a failure: there is no test yet |
| A route answers `500` after a model change | Delete the SQLite file the warning names, then start the app again |

Add `-v` to see the Python traceback of a model file or generator that fails.
