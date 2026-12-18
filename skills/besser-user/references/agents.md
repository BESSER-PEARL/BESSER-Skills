# Agent (Chatbot) Modeling Reference

Agents extend state machines with NLP — intents, entities, and platform
adapters. The `BAFGenerator` produces a runnable agent script plus config.
For plain state machines (no NLP), see `state-machines.md`.

With the `besser` command, `besser init --kind agent` and `besser model
add-intent`, `add-state`, `add-transition`, ... build the same model without
writing this Python: see `cli.md`.

**Rules that decide whether the generated agent starts.** The generator does not
report these mistakes. The agent stops when you run it:

1. A body is a whole function with one parameter written exactly
   `session: Session`: `def greet(session: Session):`. Import `Session` from
   `besser.BUML.metamodel.state_machine.state_machine`. BESSER 9.0.1 copies the
   signature as you wrote it, and the agent framework refuses any other one
   (`BodySignatureError`).
2. A condition function also takes `session` only. A second `params` parameter
   gives `Wrong Event Condition Function Signature!`.
3. Do not use `SimpleIntentClassifierConfiguration`: the generated code passes
   arguments the agent framework no longer takes (`TypeError: ... unexpected
   keyword argument 'num_words'`). Leave the classifier unset instead.
4. Put a `CustomCodeAction` alone in its body. BESSER 9.0.1 keeps the function and
   drops the other actions. Send the text from the function with
   `session.reply(...)`.
5. A function is copied alone: put its imports inside it, and do not use variables
   of your model file.

## Table of contents

- [Imports](#imports)
- [Creating an agent](#creating-an-agent)
- [Platforms](#platforms)
- [States](#states)
- [Intents and entities](#intents-and-entities)
- [Transitions](#transitions)
- [State behavior / actions](#state-behavior--actions)
- [LLM integration](#llm-integration)
- [RAG (retrieval-augmented generation)](#rag-retrieval-augmented-generation)
- [Database replies](#database-replies)
- [Intent classifier configuration](#intent-classifier-configuration)
- [ReasoningState](#reasoningstate)
- [Tools, skills, and workspaces](#tools-skills-and-workspaces)
- [Session object in body code](#session-object-in-body-code)
- [Validation](#validation)
- [Generation](#generation)
- [Complete example](#complete-example)

## Imports

```python
from besser.BUML.metamodel.state_machine.agent import (
    Agent,
    # Actions
    AgentReply, LLMReply, RAGReply, DBReply,
    # Platforms
    WebSocketPlatform, TelegramPlatform,
    # Intents & entities
    Intent, IntentParameter,
    BaseEntity, BaseEntityImpl, CustomEntity, EntityEntry,
    # Intent classifier configuration
    LLMIntentClassifierConfiguration, LLMSuite,
    # Agentic primitives
    ReasoningState, Tool, Skill, Workspace,
    # File handling
    File,
)
from besser.BUML.metamodel.state_machine.state_machine import (
    Body, Condition, CustomCodeAction, Session,
)
```

## Creating an agent

```python
agent = Agent(name="helpdesk")
```

`Agent` is a `StateMachine` — all state machine concepts (states, events,
conditions, bodies, fallback bodies, config properties) apply. See
`state-machines.md` for those building blocks.

## Platforms

Register at least one platform before generating:

```python
# WebSocket — pairs with the React chat widget from WebAppGenerator
ws = agent.use_websocket_platform()

# Telegram
tg = agent.use_telegram_platform()
```

Both methods are idempotent — calling them twice returns `None` the second
time without duplicating the platform.

Rich replies (buttons, Markdown, files, charts) are actions: see
[State behavior / actions](#state-behavior--actions). Inside a body function the
platform is the variable `platform`, not the name you gave it in the model file:

```python
def send_chart(session: Session):
    import plotly.express as px
    platform.reply_plotly(session, px.bar(x=["a", "b"], y=[1, 2]))
```

WebSocket has `reply_markdown`, `reply_options`, `reply_file`, `reply_image`,
`reply_dataframe`, `reply_plotly` and `reply_location`. Telegram has `reply_file`,
`reply_image` and `reply_location`.

## States

```python
initial  = agent.new_state(name="initial",  initial=True)
greeting = agent.new_state(name="greeting")
fallback = agent.new_state(name="fallback")
```

The first state must be `initial=True` — the metamodel raises `ValueError`
otherwise. State names must not collide with intent names (case-insensitive
— validation catches this).

To override the intent classifier for a specific state, pass
`ic_config=LLMIntentClassifierConfiguration(...)`, see
[Intent classifier configuration](#intent-classifier-configuration).

A state can also be registered as a global entry point for an intent — the
agent jumps to it from any state when that intent matches:

```python
help_state.set_global(help_intent)   # from any state, "help" goes here
```

## Intents and entities

### Intents

```python
hello = agent.new_intent(
    name="hello_intent",
    training_sentences=["Hi", "Hello", "Hey there", "Good morning"],
    description="User greets the agent",   # optional; helps LLM classifiers
)
```

### Base entities (built-in types)

```python
number_entity   = agent.new_entity(name=BaseEntityImpl.number,   base_entity=True)
datetime_entity = agent.new_entity(name=BaseEntityImpl.datetime, base_entity=True)
any_entity      = agent.new_entity(name=BaseEntityImpl.any,      base_entity=True)
```

`BaseEntityImpl` values: `number`, `datetime`, `any`.

### Custom entities (enumerated values + synonyms)

```python
size_entity = agent.new_entity(
    name="size",
    description="Pizza size",
    entries={
        "small":  ["S", "petit"],
        "medium": ["M"],
        "large":  ["L", "big"],
    },
)
topping_entity = agent.new_entity(
    name="topping",
    description="Pizza topping",
    entries={"cheese": ["mozzarella"], "mushroom": ["champignon"]},
)
```

### Slot-filling — adding parameters to an intent

Use `intent.parameter()` to attach named entity slots to an intent. These
map fragments of the user's utterance to entity values at runtime.

```python
order_pizza = agent.new_intent(
    name="order_pizza",
    training_sentences=["I want a pizza", "order me a pizza"],
)
order_pizza.parameter(name="size_param",    fragment="size",    entity=size_entity)
order_pizza.parameter(name="topping_param", fragment="topping", entity=topping_entity)
```

At runtime, `session.event.predicted_intent` holds the matched intent; read
extracted slot values via its `get_parameter(name)`:

```python
def show_order(session: Session):
    size_match = session.event.predicted_intent.get_parameter("size_param")
    if size_match:
        session.reply(f"Size: {size_match.value}")
```

## Transitions

### Intent-based transitions

```python
initial.when_intent_matched(hello).go_to(greeting)
initial.when_no_intent_matched().go_to(fallback)
```

`when_intent_matched` raises `ValueError` if the intent is not registered on
the agent or if the same intent is added twice to the same state.

### Session variable transitions

Transition when a stored session variable satisfies a predicate:

```python
import operator

routing.when_variable_matches_operation(
    var_name="mode",
    operation=operator.eq,
    target="expert",
).go_to(expert_state)

```

**Numbers: use a condition function.** BESSER 9.0.1 writes the target as text
(`operator.ge, '80'`), so comparing a number fails at run time:

```python
def passed(session: Session):
    return (session.get("score") or 0) >= 80

routing.when_condition(Condition(name="passed", callable=passed)).go_to(pass_state)
```

### File-received transitions

```python
# Accept any file type
initial.when_file_received().go_to(file_handler)

# Accept only specific types
initial.when_file_received(allowed_types=["pdf", "txt"]).go_to(doc_handler)
initial.when_file_received(allowed_types="image").go_to(image_handler)
```

### Auto (unconditional) transition

```python
greeting.go_to(initial)   # immediately moves to initial after greeting body runs
```

It must be the only transition of its state. `validate()` reports an error
otherwise.

## State behavior / actions

```python
greeting.set_body(Body(name="greet", actions=[
    AgentReply(message="Hello! How can I help you today?"),
]))
```

Actions available in a body:

| Action | Effect |
|--------|--------|
| `AgentReply(message=...)` | Send a static text reply |
| `LLMReply(prompt=..., llm_name=...)` | Generate a reply via a registered LLM |
| `LLMChatReply(prompt=..., llm_name=...)` | The same, with the conversation so far |
| `RAGReply(rag_db_name=..., prompt=...)` | Reply using a registered RAG pipeline |
| `DBReply(...)` | Query a database and reply with the result |
| `WebCrawlLLMReply(initial_url=..., ...)` | An LLM answers from crawled web pages |
| `WebSocketReplyMarkdown(message=...)`, `WebSocketReplyHTML(...)`, `WebSocketReplySpeech(...)` | Formatted text or speech |
| `WebSocketReplyOptions(options=[...], label=...)` | Buttons to choose from |
| `WebSocketReplyLocation(latitude=..., longitude=...)` | A place |
| `GUIReplyAction(gui_id=..., is_form=...)` | A `GUIModel` registered with `agent.add_gui_model(id, gui)`; react with `state.when_form_submitted(form_id)` |
| `CustomCodeAction(source="def f(session: Session): ...")` | Run a Python function (alone in its body) |

Both `prompt=` and `llm_name=` on `LLMReply` are optional — omitting
`llm_name` uses the agent's `default_llm_name`.

Options shared by several actions:

- `use_session_vars=True` on a text reply replaces `{name}` with
  `session.get("name")`.
- `store_in_session="key"` on an LLM, RAG, database or web reply keeps the result;
  `send_reply=False` does not send it.
- `input_prompt_mode="custom"` with `custom_input_prompt=...` gives the LLM that
  text instead of the user's last message.

## LLM integration

Register one or more LLMs on the agent. The first one registered
automatically becomes the default.

```python
agent.new_llm(
    name="gpt-4o",                    # the model id, as the provider names it
    provider="openai",
    parameters={"temperature": 0.2},  # passed on to the provider's API
    num_previous_messages=5,          # how many prior turns to include
)
```

**`name` is the model id**, not an alias of yours: the generated agent sends it to
the provider. The API key goes in the generated `config.yaml`, never in the model.

Supported `provider` values: `openai`, `anthropic`, `google`, `mistral`,
`deepseek`, `meta`, `qwen`, `xai`, `groq`, `together`, `openrouter`, `ollama`,
`huggingface`, `huggingface_api`, `replicate`.

Change the default after registering multiple LLMs:

```python
agent.new_llm(name="gpt-4o-mini", provider="openai")
agent.new_llm(name="qwen3:8b", provider="ollama")
agent.set_default_llm("gpt-4o-mini")
```

Use an LLM in a body via `LLMReply`:

```python
support.set_body(Body(name="answer", actions=[
    LLMReply(
        prompt="Answer the user's support question concisely.",
        llm_name="gpt-4o-mini",   # omit to use default
    )
]))
```

Validation catches references to unregistered LLM names (in `LLMReply`,
`DBReply`, `RAGReply`, `ReasoningState`, and `default_llm_name`).

## RAG (retrieval-augmented generation)

RAG replies retrieve documents from a vector store and pass them to an LLM.

```python
from besser.BUML.metamodel.state_machine.agent import (
    RAGVectorStore, RAGTextSplitter, RAGReply,
)

vector_store = RAGVectorStore(
    embedding_provider="openai",
    embedding_parameters={"model": "text-embedding-3-small"},
    persist_directory="./rag_db",
)

splitter = RAGTextSplitter(
    splitter_type="recursive_character",
    chunk_size=500,
    chunk_overlap=50,
)

rag = agent.new_rag(
    name="company_docs",
    vector_store=vector_store,
    splitter=splitter,
    llm_name="gpt-4o",   # must be a registered LLM name
    k=4,                # number of retrieved chunks
    num_previous_messages=0,
)
```

The generator creates a folder named after the RAG in lower case
(`company_docs/`). Put the PDF files there before you start the agent: it stops at
start-up when the folder is empty.

Use in a body via `RAGReply`:

```python
knowledge_state.set_body(Body(name="rag_answer", actions=[
    RAGReply(
        rag_db_name="company_docs",
        prompt="Answer based only on the retrieved context.",
    )
]))
```

## Database replies

`DBReply` queries a database and sends the result as a reply.

```python
query_state.set_body(Body(name="db_query", actions=[
    DBReply(
        db_selection_type="default",   # "default" | "custom"
        db_custom_name=None,           # required when db_selection_type="custom"
        db_query_mode="llm_query",     # "llm_query" | "sql"
        db_operation="select",         # "any" | "select" | "insert" | "update" | "delete"
        db_sql_query=None,             # raw SQL string; used when db_query_mode="sql"
        llm_name="gpt-4o",           # used when db_query_mode="llm_query"
    )
]))
```

## Intent classifier configuration

The intent classifier maps free-text input to intents. **Usually you set
nothing**:

- an agent with an LLM classifies with its default LLM;
- an agent without an LLM uses a small local neural network trained on the
  training sentences. It needs PyTorch
  (`pip install "besser-agentic-framework[torch]"`), and the generator warns
  about it.

Set one only to choose another LLM or what it reads, for the whole agent or per
state. The metamodel also has `SimpleIntentClassifierConfiguration` for the local
network, but an agent generated with it does not start (rule 3 above).

### LLMIntentClassifierConfiguration (LLM-based)

```python
llm_ic = LLMIntentClassifierConfiguration(
    llm_suite=LLMSuite.openai,
    use_intent_descriptions=True,    # use intent description= field
    use_training_sentences=False,
    use_entity_descriptions=True,
    use_entity_synonyms=True,
    llm_name="gpt-4o",              # must be a registered LLM name
)
agent.default_ic_config = llm_ic
```

`LLMSuite` values: `openai`, `huggingface`, `huggingface_inference_api`,
`replicate`, `ollama`.

Override for a single state:

```python
specialized = agent.new_state(name="specialized", ic_config=llm_ic)
```

## ReasoningState

A `ReasoningState` is an autonomous LLM loop that can use tools, skills, and
workspaces to complete multi-step tasks — no hand-written body needed.

```python
reasoning = agent.new_reasoning_state(
    name="reasoning",
    llm="gpt-4o",                 # registered LLM name
    initial=False,
    max_steps=8,                  # maximum tool-call iterations
    enable_task_planning=True,    # let the LLM plan sub-tasks
    stream_steps=True,            # stream intermediate steps to the user
    system_prompt="You are a helpful company support agent.",
    fallback_message="I could not complete the task. Please try again.",
)
```

`ReasoningState` does not accept `set_body()` or `set_fallback_body()` —
configure behavior via the constructor parameters instead.

Transition to and from a reasoning state like any other state:

```python
initial.when_no_intent_matched().go_to(reasoning)
reasoning.go_to(initial)
```

## Tools, skills, and workspaces

These primitives give a `ReasoningState` callable functions, domain
knowledge, and file-system access.

### Tools — callable Python functions

```python
agent.new_tool(
    name="search_docs",
    description="Search company docs for an answer. Returns a string.",
    code="""def search_docs(query: str) -> str:
    # implementation here
    return f"Results for: {query}"
""",
)
```

`name` must be a valid Python identifier and must match the function name in
`code`. Validation raises an error if `code` is empty or contains no `def`.

### Skills — text knowledge injected into the LLM context

```python
agent.new_skill(
    name="support_guidelines",
    content="Always be polite. Escalate billing issues to a human agent.",
    description="Customer support behavioral guidelines",
)
```

### Workspaces — file-system paths the agent can browse

```python
agent.new_workspace(
    name="knowledge_base",
    path="./docs",
    description="Company knowledge base with product manuals.",
    writable=False,
    max_read_bytes=200_000,
)
```

Validation warns when `description` is empty (the LLM may not know to use
the workspace) and errors when `path` is empty or `max_read_bytes <= 0`.

## Session object in body code

`CustomCodeAction` and `callable=` bodies run on the BESSER Agentic Framework
(BAF) and receive **its** session object. What the user sent is on
`session.event`:

```python
def handle(session: Session):
    session.set("name", "Ana")               # write a per-user variable
    name = session.get("name")               # read it (None when unset)
    text = session.event.message             # the raw text the user sent
    pred = session.event.predicted_intent    # the matched intent, see above
    session.reply(f"{name}: {text}")         # send a text reply
```

After `when_file_received`, the file is `session.event.file`.

The metamodel's `AgentSession` lists `message`, `predicted_intent`, `file`
and `chat_history`. The running session does not have them: do not use them.

## Validation

`agent.validate()` raises `ValueError` by default. Pass
`raise_exception=False` to inspect safely:

```python
result = agent.validate(raise_exception=False)
print("valid:", result["success"])
for w in result["warnings"]:
    print("warning:", w)
for e in result["errors"]:
    print("error:", e)
```

What it checks:

- **State/intent name collisions** (error) — a state and an intent share the
  same name (case-insensitive)
- **An automatic transition next to another one** (error) — `go_to` without a
  trigger must be the only transition of its state
- **Unregistered GUI** (error) — a `GUIReplyAction` whose `gui_id` was not added
  with `add_gui_model`
- **Unregistered intent in transition** (error) — `when_intent_matched`
  references an intent not added to the agent
- **Unregistered LLM references** (error) — `LLMReply`, `DBReply`,
  `RAGReply`, `ReasoningState`, or `default_llm_name` names an LLM that was
  never registered via `new_llm()`
- **Empty tool code / missing def** (error) — `Tool.code` is blank or has no
  top-level `def`
- **Invalid tool name** (error) — tool name is not a valid Python identifier
- **Empty skill content** (error) — `Skill.content` is blank
- **Empty workspace path** (error) — `Workspace.path` is blank
- **Non-positive max_read_bytes** (error) — `Workspace.max_read_bytes <= 0`
- **Missing workspace description** (warning) — LLM may not know to use it
- **Missing tool description** (warning) — LLM may not pick it up reliably

## Generation

```python
from besser.generators.agents import BAFGenerator

gen = BAFGenerator(model=agent, output_dir="./agent_output")
gen.generate()
```

Outputs:

- `{agent_name}.py` — the agent script
- `config.yaml` — runtime configuration: ports, API keys, databases
- `readme.txt` — quick start instructions, with the BAF version to install
- `tools.py` and `skills/` if the agent has tools or skills
- one folder per RAG, for its PDF files

Run it with `python {agent_name}.py` in that folder. Never print or commit the
keys in `config.yaml`. Generating again overwrites it, so keep your own copy.

**Check before you hand it over**: every body function in the generated file must
read `def name(session: Session):`.

```bash
grep -nE "def [A-Za-z_0-9]+\(session[,)]" agent_output/helpdesk.py   # must print nothing
```

See the besser-generators skill for `BAFGenerator` options:
`generation_mode` (FULL / PERSONALIZED_ONLY / CODE_ONLY), `config_path`,
`openai_api_key` for LLM-driven personalization.

## Complete example

```python
from besser.BUML.metamodel.state_machine.agent import (
    Agent, AgentReply,
)
from besser.BUML.metamodel.state_machine.state_machine import Body, Session

agent = Agent(name="helpdesk")
agent.use_websocket_platform()

# Entities
product_entity = agent.new_entity(
    name="product",
    description="Product name",
    entries={"laptop": ["notebook", "computer"], "phone": ["mobile", "cell"]},
)

# Intents
hello = agent.new_intent(
    name="hello_intent",
    training_sentences=["Hi", "Hello", "Hey there", "Good morning"],
)
buy = agent.new_intent(
    name="buy_intent",
    training_sentences=["I want to buy", "purchase", "order"],
)
buy.parameter(name="product_param", fragment="product", entity=product_entity)

# States
initial   = agent.new_state(name="initial",   initial=True)
greeting  = agent.new_state(name="greeting")
buying    = agent.new_state(name="buying")
fallback  = agent.new_state(name="fallback")

# Transitions
initial.when_intent_matched(hello).go_to(greeting)
initial.when_intent_matched(buy).go_to(buying)
initial.when_no_intent_matched().go_to(fallback)

# Bodies
greeting.set_body(Body(name="greet", actions=[
    AgentReply(message="Hello! How can I help you?"),
]))

def show_product(session: Session):
    p = session.event.predicted_intent.get_parameter("product_param")
    session.reply(f"Adding {p.value if p else 'item'} to your cart!")

buying.set_body(Body(name="show_product", callable=show_product))

fallback.set_body(Body(name="fallback_body", actions=[
    AgentReply(message="Sorry, I didn't understand. Can you rephrase?"),
]))

# Return to initial after each turn
greeting.go_to(initial)
buying.go_to(initial)
fallback.go_to(initial)

result = agent.validate(raise_exception=False)
assert result["success"], result["errors"]

from besser.generators.agents import BAFGenerator
gen = BAFGenerator(model=agent, output_dir="./agent_output")
gen.generate()
```
