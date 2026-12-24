# Agent and specialty generators

Reference for generators that target chatbots, quantum circuits, neural
networks, business processes, or infrastructure. Read this when the user is running
`BAFGenerator`, `QiskitGenerator`, `TerraformGenerator`,
`DockerComposeGenerator`, `BPMNGenerator`, `PytorchGenerator`, `TFGenerator` or
`TimeSeriesForecasterGenerator`.

## BAFGenerator (chatbots)

```python
from besser.generators.agents import BAFGenerator
gen = BAFGenerator(model=agent, output_dir="./agent_output")
gen.generate()
```

| Aspect | Detail |
|--------|--------|
| Input | `Agent` (from `besser.BUML.metamodel.state_machine.agent`) |
| Output | `{agent_name}.py`, `config.yaml`, `readme.txt`; `tools.py`, `skills/` and one folder per RAG when the model has them |
| Options | `generation_mode` (`FULL`, `PERSONALIZED_ONLY`, `CODE_ONLY`), `config_path` (a JSON file) / `config` for personalization, `openai_api_key` for LLM personalization, `config_yaml` to supply your own `config.yaml` |
| Warning | It does not check that the agent can start. The **besser-user** skill's `references/agents.md` lists what stops it (a body without `session: Session`, for example) |
| Run | Install what `readme.txt` says, put the API keys in `config.yaml`, then `python {agent_name}.py`. An agent without an LLM needs PyTorch |
| Regeneration | `generate()` overwrites `config.yaml` too: keep a copy of your keys outside the folder. Where the `besser` command exists, `besser regenerate agent` and `besser apply` keep your edits |

For agent modeling itself (states, intents, training sentences,
transitions), see the **besser-user** skill's `references/agents.md`.

## QiskitGenerator (quantum)

```python
from besser.generators.qiskit import QiskitGenerator
gen = QiskitGenerator(model=circuit, output_dir="./output")
gen.generate()
```

| Aspect | Detail |
|--------|--------|
| Input | `QuantumCircuit` (from `besser.BUML.metamodel.quantum`) |
| Output | Single file: `qiskit_circuit.py` |
| Options | `backend_type` (`aer_simulator`, `fake_backend`, `ibm_quantum`), `shots` (default 1024), `provider` (`ibm`, or `quobly` for Quobly's emulator) |
| Error | `ValueError` if `backend_type` is invalid. |
| Note | `qiskit` is required to *run* the generated code, not to generate it. |

## TerraformGenerator (infrastructure)

```python
from besser.generators.terraform import TerraformGenerator
# the first parameter is named `deployment_model`, not `model`
gen = TerraformGenerator(deployment_model=deployment_model, output_dir="./infra")
gen.generate()
```

| Aspect | Detail |
|--------|--------|
| Input | cloud `DeploymentModel` (`besser.BUML.metamodel.deployment`) |
| Output | `.tf` files per cluster |
| Providers | GCP and AWS supported. |
| Gotcha | A missing `config_file` or another provider is logged, not raised: check that files were written |

## PytorchGenerator / TFGenerator (neural networks)

```python
# the NN generators live under besser.generators.nn.* (no top-level pytorch/tf module)
from besser.generators.nn.pytorch.pytorch_code_generator import PytorchGenerator

gen = PytorchGenerator(model=nn_model, output_dir="./output")   # default: subclassing API
gen.generate()

# generation_type is a CONSTRUCTOR argument, not a generate() argument:
PytorchGenerator(model=nn_model, output_dir="./output", generation_type="sequential").generate()
```

| Aspect | Detail |
|--------|--------|
| Input | NN model (`besser.BUML.metamodel.nn`) |
| Output | A PyTorch (or TensorFlow) script |
| Options | `generation_type`: `"subclassing"` or `"sequential"` (PyTorch refuses recurrent layers in sequential mode) |

`TFGenerator` (import `from besser.generators.nn.tf.tf_code_generator import TFGenerator`)
works the same way for TensorFlow targets.

## TimeSeriesForecasterGenerator

```python
from besser.BUML.metamodel.nn import NN, Configuration, LinearLayer
from besser.generators.nn.forecaster import ForecastConfig, TimeSeriesForecasterGenerator

# 24 past months plus the sine and cosine of the month in, the next 12 months out
network = NN(name="mlp")
network.add_layer(LinearLayer(name="hidden", in_features=26, out_features=32, actv_func="relu"))
network.add_layer(LinearLayer(name="output", in_features=32, out_features=12))
network.add_configuration(Configuration(
    batch_size=32, epochs=60, learning_rate=0.003, optimizer="adamW",
    loss_function="mse", metrics=["mae"]))

config = ForecastConfig(window=24, horizon=12, season=12)
TimeSeriesForecasterGenerator(network, config, output_dir="./output").generate()
```

| Aspect | Detail |
|--------|--------|
| Input | NN model whose last layer returns `horizon` values, with a `Configuration` using the `mse` loss |
| Output | `forecaster_<model name>.py`: training, `predict`, `save`/`load`, a backtest against the seasonal naive forecast, and a command line for a CSV file |
| Options | in `ForecastConfig`: `window`, `horizon`, `season`, `log`, `difference`, `calendar`, `standardize`, `seeds` |
| Error | It checks the network first and lists every problem at once |

## DockerComposeGenerator

```python
from besser.generators.docker_compose import DockerComposeGenerator
gen = DockerComposeGenerator(model=uml_deployment_model, output_dir="./output")
gen.generate()
```

| Aspect | Detail |
|--------|--------|
| Input | **UML** `DeploymentModel` (`besser.BUML.metamodel.uml_deployment`), not the cloud one. See the besser-user skill's `references/other-models.md` |
| Output | `docker-compose.yml`. A local artifact gets `build: ./<name>`: you supply that folder |
| Error | `ValueError` when two artifacts map to the same service name |

## BPMNGenerator

```python
from besser.generators.bpmn import BPMNGenerator
gen = BPMNGenerator(model=bpmn_model, output_dir="./output")
gen.generate()
```

| Aspect | Detail |
|--------|--------|
| Input | `BPMNModel` (`besser.BUML.metamodel.bpmn`) |
| Output | `bpmn_diagram.bpmn`, BPMN 2.0 XML for Camunda, bpmn-js and others |
| Options | `file_name` |
