# Other B-UML Models and Importers

Models that are not covered by a reference of their own, and the importers that
turn existing files into B-UML. Read this for a BPMN process, a UML component or
UML deployment diagram, a knowledge graph (OWL/RDF), or when the user already has
a draw.io, OWL or SDMX file.

## Table of contents

- [BPMN process](#bpmn-process)
- [UML component diagram](#uml-component-diagram)
- [UML deployment diagram and Docker Compose](#uml-deployment-diagram-and-docker-compose)
- [Knowledge graph](#knowledge-graph)
- [Importers](#importers)

| Model | Package | Generator |
|-------|---------|-----------|
| BPMN process | `besser.BUML.metamodel.bpmn` | `BPMNGenerator` (BPMN 2.0 XML) |
| UML component diagram | `besser.BUML.metamodel.uml_component` | none |
| UML deployment diagram | `besser.BUML.metamodel.uml_deployment` | `DockerComposeGenerator` |
| Cloud deployment | `besser.BUML.metamodel.deployment` | `TerraformGenerator`, see `deployment.md` |
| Knowledge graph | `besser.BUML.metamodel.kg` | none; converts to a class diagram |

All of them have `validate(raise_exception=False)`, with the same result dict as
`DomainModel`, except the cloud deployment and the knowledge graph.

## BPMN process

```python
from besser.BUML.metamodel.bpmn import (
    BPMNModel, Process, Task, TaskType, StartEvent, EndEvent, SequenceFlow,
)
from besser.generators.bpmn import BPMNGenerator

start = StartEvent(name="received")
review = Task(name="Review order", task_type=TaskType.USER)
end = EndEvent(name="done")
process = Process(
    name="Order Review",
    flow_nodes={start, review, end},
    sequence_flows={SequenceFlow(start, review), SequenceFlow(review, end)},
)
model = BPMNModel(name="OrderReview", processes={process})
model.validate()

BPMNGenerator(model=model, output_dir="./output").generate()   # bpmn_diagram.bpmn
```

Names of BPMN elements may hold spaces. Gateways, lanes and data objects are in
the same package. `AgenticTask`, `AgenticLane` and `AgenticGateway` describe a
process run by AI agents.

## UML component diagram

```python
from besser.BUML.metamodel.uml_component import (
    Component, ComponentModel, Interface, InterfaceProvided, InterfaceRequired,
)

orders_api = Interface("IOrders")
shop = Component("Shop")
web = Component("WebUI")
model = ComponentModel(
    "shop",
    components={shop, web},
    interfaces={orders_api},
    relationships={InterfaceProvided(shop, orders_api), InterfaceRequired(web, orders_api)},
)
model.validate()
```

`AgenticComponentModel` adds agents, skills, tools and LLMs. Its dependencies
(`AgenticEdgeKind`) are `KNOWS`, `USES`, `SUPERVISES`, `SUBMITS` and
`COLLABORATES`. Older code with `HAS`, `DELEGATES`, `REVISES`, `GRANTED`,
`IMPLEMENTS` or `Permission` no longer runs.

## UML deployment diagram and Docker Compose

```python
from besser.BUML.metamodel.structural import Multiplicity
from besser.BUML.metamodel.uml_deployment import (
    Artifact, DeploymentModel, DeploymentRelation, Locality, Node, NodeKind,
)
from besser.generators.docker_compose import DockerComposeGenerator

runtime = Node("AppRuntime", kind=NodeKind.EXECUTION_ENVIRONMENT)
api = Artifact("api", locality=Locality.LOCAL)          # build: ./api
cache = Artifact("redis", locality=Locality.EXTERNAL)   # image: redis:latest
model = DeploymentModel(
    "shop",
    nodes={runtime},
    artifacts={api, cache},
    relationships={
        DeploymentRelation(api, runtime, multiplicity=Multiplicity(1, 3)),   # 3 replicas
        DeploymentRelation(cache, runtime),
    },
)
DockerComposeGenerator(model, output_dir="./output").generate()   # docker-compose.yml
```

A `LOCAL` artifact gets `build: ./<name>`: you supply that folder and its
Dockerfile. Do not star-import this package together with
`besser.BUML.metamodel.deployment`: both define `Node` and `DeploymentModel`.

## Knowledge graph

An ontology as classes, properties, individuals and literals. Usually you import
one and turn it into a class diagram:

```python
from besser.BUML.notations.kg_rdf import owl_file_to_knowledge_graph
from besser.BUML.notations.kg_to_buml import kg_to_class_diagram

graph = owl_file_to_knowledge_graph("ontology.ttl")     # .owl .rdf .xml .nt .n3 too
result = kg_to_class_diagram(graph, model_name="MyDomain")

model = result.domain_model       # classes, associations, generalizations, OCL constraints
for warning in result.warnings:   # what has no clean B-UML counterpart
    print(warning.code, warning.message)
```

No LLM is involved. `besser.utilities.kg_to_buml` is another, LLM-based function
under a deprecated name (now `kg_llm_to_buml`): it needs an OpenAI key.

## Importers

| You have | Call | Gives |
|----------|------|-------|
| PlantUML class diagram | `plantuml_to_buml(path)`, see `plantuml.md` | `DomainModel` |
| draw.io class diagram | `structural_drawio_to_buml(drawio_file_path=path)` from `besser.BUML.notations.structuralDrawIO` | `DomainModel` |
| OWL / RDF file | `owl_file_to_knowledge_graph(path)`, above | `KnowledgeGraph` |
| SDMX statistics dataflow | `sdmx_to_buml("eurostat", "une_rt_m")` from `besser.utilities.sdmx_to_buml` (reads the provider's API) | `DomainModel` |
| Downloaded SDMX-ML structure file | `sdmx_xml_to_buml(xml_bytes)` from the same package | `DomainModel` |

With the `besser` command, `besser convert` also imports CSV files and existing
Python code: see `cli.md`. Run `validate()` on every imported model.
