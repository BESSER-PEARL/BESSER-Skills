# Adding a New Metamodel / Sub-DSL

For adding a new model type under `besser/BUML/metamodel/` (e.g. a new DSL
alongside structural, state_machine, object, feature_model, etc.).

## Step 1: Design the metamodel

Create new classes in `besser/BUML/metamodel/your_dsl/`:

```
besser/BUML/metamodel/your_dsl/
  __init__.py
  your_dsl.py    # metamodel classes
```

Follow existing patterns:
- Extend `NamedElement` or `Element` as base classes.
- Use private properties with getter/setter validation.
- Keep naming consistent with existing metamodel packages.

## Step 2: Add converters (if web editor integration needed)

Converters translate between frontend JSON and B-UML objects:

```
besser/utilities/web_modeling_editor/backend/services/converters/
  json_to_buml/your_dsl_diagram_processor.py    # JSON → BUML
  buml_to_json/your_dsl_diagram_converter.py    # BUML → JSON
```

UML diagrams travel as `{nodes, edges}` (the v4 format). The fields per type are in
`docs/source/migrations/uml-v4-shape.md`: update it with your converter. An older
`{elements, relationships}` diagram is refused, so do not write a reader for it.

Converters must be symmetric: any feature supported in one direction must
work in the other. Test round-trips: `JSON → BUML → JSON` should produce the
original.

## Step 3: Add validation

If the metamodel has constraints beyond what setters enforce:

```python
def validate(self, raise_exception=True):
    errors = []
    warnings = []
    # Check structural rules
    if some_bad_condition:
        errors.append("Descriptive error message")
    result = {"success": len(errors) == 0, "errors": errors, "warnings": warnings}
    if raise_exception and errors:
        raise ValueError("\n".join(errors))
    return result
```

## Step 4: Wire into backend

Under `besser/utilities/web_modeling_editor/backend/`:

- Put the work in `services/`, and a thin endpoint in the matching router of
  `routers/` (`conversion_router.py`, `generation_router.py`,
  `validation_router.py`, ...) with `@handle_endpoint_errors`. `services/` never
  imports `routers/`.
- Add Pydantic request/response models in `models/`.
- Hook the model's `validate()` into `/validate-diagram` if applicable.
- The response models changed? CI compares the OpenAPI schema with the editor's.

Two more places read every model kind:

- `besser/utilities/buml_code_builder/`: the model as Python code, for exports. A new
  kind needs a builder, and `project_builder.py` must know it.
- `besser/cli/starters/`, where that folder exists: the `besser` command needs a
  starter per kind (see `command-line.md`).

For the editor side, follow
`docs/source/contributing/diagram_dsl_workflow.rst`.

## Step 5: Write tests

Place tests in `tests/BUML/metamodel/your_dsl/`:
- Valid model construction tests.
- Invalid model tests (expect `ValueError`, `TypeError`).
- Round-trip converter tests if applicable.

See `testing.md` for conventions.

## Step 6: Document

- Metamodel docs: `docs/source/buml_language/model_types/your_dsl.rst`
- Add it to the toctree of `docs/source/buml_language/model_types.rst`.

For the user-facing shape your documentation should take, look at how
existing metamodels are presented in the **besser-user** skill's
`references/` (e.g. `class-diagram.md`, `feature-models.md`,
`object-models.md`) — those are the end-user reference your new DSL will
eventually want a counterpart to.
