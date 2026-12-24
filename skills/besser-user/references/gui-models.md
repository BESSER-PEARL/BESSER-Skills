# GUI Modeling Reference

GUI models define screens, data bindings, and navigation for generators
that produce UI code. Required by `WebAppGenerator` and `FlutterGenerator`,
optional for `DjangoGenerator`.

## Imports

```python
from besser.BUML.metamodel.gui import (
    GUIModel, Module, Screen,
    Table, FieldColumn, LookupColumn, DataBinding,
    DataList, DataSourceElement,
    Button, ButtonType, ButtonActionType,
)
```

With the `besser` command, `besser init --kind gui` writes a starter (beside a
class diagram you already have, it sets up the web app and keeps the diagram), and
`besser model add-screen`, `add-menu`, `add-page`, `add-card` and `add-chart`
build the screens: see `cli.md`.

## Which list element for which generator

| Target | Use | Result |
|--------|-----|--------|
| `WebAppGenerator`, `ReactGenerator` | `Table` with a `DataBinding` | a table with add, edit and delete |
| `DjangoGenerator`, `FlutterGenerator` | `DataList` with `DataSourceElement`s | list and form pages |

A `DataList` in a React app only displays the records. `DjangoGenerator` writes
no list pages for a `Table`.

## Tables (React and web app)

```python
book_table = Table(
    name="book_table",
    title="Books",
    columns=[
        FieldColumn(label="Title", field=title),     # a Property of the bound class
        FieldColumn(label="Pages", field=pages),
    ],
    action_buttons=True,                             # add, edit, delete
    show_pagination=True,
    data_binding=DataBinding(domain_concept=book),   # a Class of your DomainModel
)
```

`LookupColumn(label="Author", path=written_by, field=author_name)` shows an
attribute of a related object, through an association end.

## Data lists (Django and Flutter)

`DataSourceElement` binds a domain class to a UI element, picking which
fields appear. `DataList` groups one or more sources into a displayable
list.

```python
# Bind the Book class — show title and pages columns
book_source = DataSourceElement(
    name="book_list",
    dataSourceClass=book,        # a Class from your DomainModel
    fields={title, pages},       # Property objects from that Class
)

author_source = DataSourceElement(
    name="author_list",
    dataSourceClass=author,
    fields={author_name, email},
)

book_list   = DataList(name="BookList",   description="Shows books",
                       list_sources={book_source})
author_list = DataList(name="AuthorList", description="Shows authors",
                       list_sources={author_source})
```

## Screens and navigation

Mark exactly one screen as `is_main_page=True` — that is the landing page.

`description` is the page's title: the React page file is named after it
(`"Author management"`), so give each screen its own. `route_path="/authors"` sets
the address.

```python
home = Screen(
    name="Home",
    description="Home page",
    view_elements={book_list},
    is_main_page=True,
)

authors_page = Screen(
    name="Authors",
    description="Author management",
    view_elements={author_list},
    route_path="/authors",
)

to_authors = Button(
    name="to_authors", description="", label="Authors",
    buttonType=ButtonType.TextButton,
    actionType=ButtonActionType.Navigate,
    targetScreen=authors_page,
)
home.view_elements = {book_list, to_authors}
```

If no screen is marked `is_main_page=True`, `DjangoGenerator` logs
`No main page found.` and continues; the React app opens on the first screen.

## Assembling the model

```python
module = Module(name="main", screens={home, authors_page})

gui = GUIModel(
    name="MyApp",
    package="com.example",
    versionCode="1",
    versionName="1.0",
    description="Library app",
    modules={module},
)
```

## Using with WebAppGenerator

```python
from besser.generators.web_app import WebAppGenerator

gen = WebAppGenerator(
    model=domain_model,   # your DomainModel
    gui_model=gui,        # the GUIModel above
    output_dir="./webapp",
)
gen.generate()
# Run with: cd webapp && docker compose up --build
```

## Gotchas

- **No main page**: at least one `Screen` must have `is_main_page=True`.
- **Field references**: `fields={...}` must reference `Property` objects
  from the bound class, not just names. Reuse the `Property` instances you
  built when defining the class.
- **Class missing from DomainModel**: the class referenced by
  `dataSourceClass` must be in `domain_model.types`. Otherwise the
  generated app cannot resolve it.
