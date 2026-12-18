# B-UML Structural Metamodel Reference

Full reference for building B-UML domain models in Python. Read this when the
user is constructing classes, attributes, associations, enumerations,
generalizations, or methods, or when they hit a metamodel-related question
that the SKILL.md overview does not cover.

## Table of contents

- [Imports](#imports)
- [Naming rules](#naming-rules)
- [Classes and attributes](#classes-and-attributes)
- [Primitive types](#primitive-types)
- [Enumerations](#enumerations)
- [Associations](#associations)
- [Association classes](#association-classes)
- [Inheritance / generalizations](#inheritance--generalizations)
- [Generalization sets](#generalization-sets)
- [Methods](#methods)
- [Assembling the model](#assembling-the-model)
- [Validation](#validation)
- [Complete example](#complete-example)

## Imports

```python
from besser.BUML.metamodel.structural import (
    DomainModel, Class, Property, Multiplicity,
    BinaryAssociation, Generalization,
    Enumeration, EnumerationLiteral,
    Method, Parameter, MethodImplementationType, AssociationClass,
    GeneralizationSet,
    StringType, IntegerType, FloatType, BooleanType,
    DateType, DateTimeType, TimeType, TimeDeltaType,
    UNLIMITED_MAX_MULTIPLICITY,  # 9999, means "many"
)
```

## Naming rules

Almost every class in B-UML descends from `NamedElement`. Names must:

- not contain spaces (use `My_Name`, not `My Name`)
- not contain hyphens (use `my_name`, not `my-name`)
- be unique within their owning collection (no two classes with the same
  name in a `DomainModel`, no two literals with the same name in an
  `Enumeration`, etc.)

Conventions (style, not enforced): `PascalCase` for classes and enums,
`UPPER_CASE` for enumeration literals, and `snake_case` *or* `camelCase` for
attributes/association ends — BESSER only forbids spaces and hyphens, so
both `written_by` and `writtenBy` are valid (this reference uses camelCase
for association ends in places). Pick one and stay consistent.

A name must also be a valid identifier (`2nd`, `price$`): construction accepts
it, but `validate()` reports an error and the Python generators refuse the model.
Using a Python keyword as a name (`class`, `from`, `import`, ...) only logs a
warning. Avoid them anyway: they break generated code.

## Classes and attributes

```python
title = Property(name="title", type=StringType)
pages = Property(name="pages", type=IntegerType)
book = Class(name="Book", attributes={title, pages})

# Abstract class — cannot be instantiated directly
publication = Class(name="Publication", is_abstract=True)

# Read-only class — no instance can be modified after creation
config = Class(name="Config", is_read_only=True)

# Optionally mark a primary key — is_id is False by default, only one per class
book_id = Property(name="id", type=IntegerType, is_id=True)

# Optionally mark a field as nullable — is_optional is False by default
nickname = Property(name="nickname", type=StringType, is_optional=True)

# is_id and is_optional are mutually exclusive — setting both raises ValueError

# Read-only property — the server owns it: a generated API ignores a value a client sends
created_at = Property(name="createdAt", type=DateTimeType, is_read_only=True)

# Inclusive value range on an int or float — either bound can be set alone
age = Property(name="age", type=IntegerType, min_value=0, max_value=130)

# Several external ids on one class form one composite unique key
room_number = Property(name="roomNumber", type=IntegerType, is_external_id=True)
```

Prefer `min_value`/`max_value` to an OCL invariant for a simple bound: the SQL,
SQLAlchemy, Pydantic, backend, Django and React generators all read it. A bound
on another type, or a minimum above the maximum, raises `ValueError`.

`is_derived=True` marks an attribute the server computes. The generated create
schema leaves it out, so your own code has to set it.

`is_abstract` is `False` by default. Abstract classes are typically used as
parents in a generalization — see [Inheritance / generalizations](#inheritance--generalizations).

Attributes are `Property` objects whose `type` is a primitive type, an
`Enumeration`, or another `Class` (when used as an association end).

## Primitive types

The metamodel ships pre-built singleton instances:

| Singleton | Equivalent string |
|-----------|-------------------|
| `StringType` | `"str"` |
| `IntegerType` | `"int"` |
| `FloatType` | `"float"` |
| `BooleanType` | `"bool"` |
| `DateType` | `"date"` |
| `DateTimeType` | `"datetime"` |
| `TimeType` | `"time"` |
| `TimeDeltaType` | `"timedelta"` |
| `AnyType` | `"any"` |

Both forms work — `Property(name="x", type=StringType)` and
`Property(name="x", type="str")` produce the same result. Prefer the
singletons for IDE autocomplete.

## Enumerations

```python
genre = Enumeration(name="Genre", literals={
    EnumerationLiteral(name="FICTION"),
    EnumerationLiteral(name="SCIENCE"),
    EnumerationLiteral(name="HISTORY"),
})

# Use as an attribute type
book_genre = Property(name="genre", type=genre)

# Access literals by name: genre.FICTION, genre.SCIENCE
```

**Default of an enum attribute: the literal's name, as a string.**

```python
book_genre = Property(name="genre", type=genre, default_value="FICTION")
```

Do not pass the literal object (`default_value=genre.FICTION`): `validate()`
accepts it, then the generators raise `InvalidDefaultValueError`. A name that is
no literal of the enumeration is a `validate()` error.

The same error comes from any default that is not a literal of the attribute's
type, such as `"abc"` for an `int` or an expression.

## Associations

A `BinaryAssociation` connects two classes via two `Property` ends. Each end
declares the *target* class and the cardinality from the other side.

```python
located_in = Property(name="locatedIn", type=library, multiplicity=Multiplicity(1, 1))
has_books  = Property(name="has",       type=book,    multiplicity=Multiplicity(0, "*"))

lib_book = BinaryAssociation(name="lib_book", ends={located_in, has_books})
```

**End name uniqueness:** for any class, all the ends that navigate *away*
from it (the opposite ends across all its associations) must have unique
names — they become that class's navigable properties in generated code.
For example, if `Doctor` participates in two associations (to `Appointment`
and to `Patient`), the ends pointing away from `Doctor` must not share a
name:

```python
# WRONG — Doctor has two opposite ends both named "appointments"
Property(name="appointments", type=appointment)  # in association 1
Property(name="appointments", type=patient)      # in association 2

# CORRECT — distinct names
Property(name="appointments", type=appointment)
Property(name="patients",     type=patient)
```

`Multiplicity(min, max)` — `max` accepts `"*"` or `UNLIMITED_MAX_MULTIPLICITY`
(=9999) for "many".

Common cardinalities:

| Pattern | Multiplicity |
|---------|-------------|
| Exactly one | `Multiplicity(1, 1)` |
| Optional (0..1) | `Multiplicity(0, 1)` |
| One or more | `Multiplicity(1, "*")` |
| Zero or more | `Multiplicity(0, "*")` |

By default both ends are navigable (`is_navigable=True`). To make an
association directed, set `is_navigable=False` on the end that should not
be traversed:

```python
# User follows User — navigable from follower to followed, not the reverse
follows     = Property(name="follows",    type=user, multiplicity=Multiplicity(0, "*"))
followed_by = Property(name="followedBy", type=user, multiplicity=Multiplicity(0, "*"),
                       is_navigable=False)
follow_rel  = BinaryAssociation(name="follow_rel", ends={follows, followed_by})
```

At least one end must stay navigable, and in a composition the part end must be.
`BinaryAssociation` raises `ValueError` otherwise.

A `BinaryAssociation` can also connect a class to itself (self-referential).
Both ends have the same `type` — give them distinct names:

```python
# An Employee can manage 0..* other Employees
manages     = Property(name="manages",     type=employee, multiplicity=Multiplicity(0, "*"))
managed_by  = Property(name="managedBy",   type=employee, multiplicity=Multiplicity(0, 1))
supervision = BinaryAssociation(name="supervision", ends={manages, managed_by})
```

For composition (whole-part ownership where the part cannot exist without
the whole), set `is_composite=True` on the end that navigates **to the
whole** — i.e., the end whose `type` is the container class. This is the
end written from the part's point of view ("I belong to a Library").

```python
# Library (whole) owns Books (parts).
# has_books  — navigates from Library to its parts (Books)
# in_library — navigates from a Book back to its container (Library) → mark this one
has_books  = Property(name="hasBooks",  type=book,    multiplicity=Multiplicity(0, "*"))
in_library = Property(name="inLibrary", type=library, multiplicity=Multiplicity(1, 1), is_composite=True)
lib_book   = BinaryAssociation(name="lib_book", ends={has_books, in_library})
```

A quick check: the upper bound of the `is_composite=True` end is `1`, since a
part belongs to at most one whole. `validate()` warns `Part with several wholes:`
when it is not, which usually means the flag is on the wrong end.

Generated backends delete the parts with their whole.

## Association classes

An `AssociationClass` is both a class (with its own attributes) and a
binary association between two classes. Define the `BinaryAssociation`
first, then wrap it with `AssociationClass`.

```python
# Classes
person  = Class(name="Person",  attributes={Property(name="name",  type=StringType)})
project = Class(name="Project", attributes={Property(name="title", type=StringType)})

# Underlying association
person_end  = Property(name="person",  type=person,  multiplicity=Multiplicity(0, "*"))
project_end = Property(name="project", type=project, multiplicity=Multiplicity(0, "*"))
assignment_assoc = BinaryAssociation(name="assignment_assoc", ends={person_end, project_end})

# Association class — adds attributes to the link itself
role       = Property(name="role",       type=StringType)
start_date = Property(name="startDate",  type=DateType)
Assignment = AssociationClass(
    name="Assignment",
    attributes={role, start_date},
    association=assignment_assoc,
)
```

Add both the `AssociationClass` and its underlying `BinaryAssociation` to
the model:

```python
model = DomainModel(
    name="MyModel",
    types={person, project, Assignment},
    associations={assignment_assoc},
)
```

## Inheritance / generalizations

```python
person = Class(name="Person", attributes={name_prop, email_prop})
employee = Class(name="Employee", attributes={salary_prop})
gen = Generalization(general=person, specific=employee)
# employee inherits person's attributes
```

`general` is the parent, `specific` is the child. A class cannot generalize
itself; circular inheritance is rejected at `model.validate()`.

## Generalization sets

A `GeneralizationSet` groups related generalizations and annotates the
partition with two UML constraints:

- `is_disjoint=True` — an instance can belong to **at most one** subclass
- `is_complete=True` — every instance of the superclass **must** belong to a subclass

```python
gen_lecture = Generalization(general=course, specific=lecture_course)
gen_lab     = Generalization(general=course, specific=lab_course)

course_partition = GeneralizationSet(
    name="CourseTypes",
    generalizations={gen_lecture, gen_lab},
    is_disjoint=True,   # a course cannot be both a lecture and a lab
    is_complete=True,   # every course must be one of the two
)
```

`GeneralizationSet` is a standalone construct — it references
`Generalization` objects already registered in the `DomainModel` but is
not itself added to the model.

## Methods

```python
# Method with a return type
greet = Method(
    name="greet",
    parameters=[Parameter(name="message", type=StringType)],
    type=StringType,    # return type
)
person.add_method(greet)

# Parameter with a default value
send = Method(
    name="send",
    parameters=[
        Parameter(name="message", type=StringType),
        Parameter(name="retries", type=IntegerType, default_value=3),
    ],
)
person.add_method(send)

# Void method — omit type= (defaults to None, meaning no return value)
notify = Method(
    name="notify",
    parameters=[Parameter(name="message", type=StringType)],
)
person.add_method(notify)
```

Methods can also carry a Python implementation using
`MethodImplementationType.CODE`. Assign the source to `.code` after
construction:

```python
decrease_stock = Method(
    name="decrease_stock",
    parameters=[Parameter(name="qty", type=IntegerType)],
    implementation_type=MethodImplementationType.CODE,
)
decrease_stock.code = """def decrease_stock(self, qty: int):
    if qty <= 0:
        raise ValueError("Quantity must be positive")
    if qty > self.stock:
        raise ValueError(f"Only {self.stock} items available")
    self.stock -= qty
"""
book.methods = {decrease_stock}
```

Other implementation types:

| `MethodImplementationType` | Holds |
|----------------------------|-------|
| `CODE` | a Python function in `code` |
| `BAL` | BESSER Action Language in `code` |
| `STATE_MACHINE` | `state_machine=` a `StateMachine` |
| `QUANTUM_CIRCUIT` | `quantum_circuit=` a `QuantumCircuit` |
| `NEURAL_NETWORK` | `neural_network=` an `NN` |

`BackendGenerator` writes a REST endpoint for every method. One without an
implementation answers `501`. See the besser-generators skill for the body rules.

## Assembling the model

```python
model = DomainModel(
    name="Library_model",
    types={library, book, author, genre},   # classes + enumerations
    associations={lib_book, book_author},
    generalizations={gen},
)
```

Every class, enumeration, and data type referenced anywhere in the model
must appear in `types`. Associations and generalizations referencing
unlisted types fail validation.

## Validation

`validate()` raises `ValueError` by default when the model has errors.
Use `raise_exception=False` to get the result dict without an exception:

```python
# Safe inspection — never raises
result = model.validate(raise_exception=False)
if not result["success"]:
    for error in result["errors"]:
        print(error)

# Let it raise — useful in scripts where you want to fail fast
model.validate()  # raises ValueError listing all errors if invalid
```

Always call `validate()` before generating.

**Errors** stop you. The generated code would not run:

- a generalization, association end, attribute type or constraint context that
  is not in `types`
- impossible multiplicity bounds (`min` above `max`)
- circular inheritance
- an attribute that shadows one of a parent class
- two association ends of one name reachable from a class, inherited ones included
- a name that is not a valid identifier
- an enumeration default that names none of its literals
- an association with no navigable end, or a composition whose part end is not navigable
- **a method that shares its name with an attribute or an association end of the
  same class**

**Warnings** are legal UML that breaks some generators. Read them too: each says
which generator is affected and how to fix the model. The common ones are
`Mandatory creation cycle:`, `Python keyword name:`, `Class names differ only in
case:`, `Join table name clash:`, `Attribute 'id' is not the identifier:`,
`Empty enumeration:`, `Class-typed attribute:` (use an association instead),
`Isolated class:` and `Part with several wholes:`.

`validate()` does not parse OCL text: see `ocl.md`.

The last error is worth spelling out. Generated code reaches an
attribute and a method through the same name, so an object cannot carry both:
declare `check_in` as a date *and* as a method and one of them becomes
unreachable — a body reading `self.check_out - self.check_in` subtracts two
methods instead of two dates, and the failure only shows up at runtime. Rename
one of the two; the action usually reads better as a verb phrase anyway
(`register_arrival` beside a `check_in` date).

## Complete example

```python
from besser.BUML.metamodel.structural import (
    DomainModel, Class, Property, Multiplicity,
    BinaryAssociation, StringType, IntegerType, DateType
)

# Classes
library_name = Property(name="name", type=StringType)
address = Property(name="address", type=StringType)
library = Class(name="Library", attributes={library_name, address})

title   = Property(name="title",   type=StringType)
pages   = Property(name="pages",   type=IntegerType)
release = Property(name="release", type=DateType)
book    = Class(name="Book", attributes={title, pages, release})

author_name = Property(name="name",  type=StringType)
email       = Property(name="email", type=StringType)
author      = Class(name="Author", attributes={author_name, email})

# Associations
located_in = Property(name="locatedIn", type=library, multiplicity=Multiplicity(1, 1))
has        = Property(name="has",       type=book,    multiplicity=Multiplicity(0, "*"))
lib_book   = BinaryAssociation(name="lib_book", ends={located_in, has})

publishes  = Property(name="publishes", type=book,   multiplicity=Multiplicity(0, "*"))
written_by = Property(name="writtenBy", type=author, multiplicity=Multiplicity(1, "*"))
book_author = BinaryAssociation(name="book_author", ends={written_by, publishes})

# Model
library_model = DomainModel(
    name="Library_model",
    types={library, book, author},
    associations={lib_book, book_author},
)

assert library_model.validate()["success"]
```
