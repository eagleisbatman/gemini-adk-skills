# Google ADK (Agent Development Kit) Python — Codex Reference

## Overview

ADK is an open-source, code-first Python toolkit for building, evaluating, and deploying AI agents. Optimized for Gemini but model-agnostic. Install: `pip install google-adk`

## Project Structure (Required)

```
my_agent/
├── __init__.py       # MUST contain: from . import agent
├── agent.py          # MUST define: root_agent = Agent(...) OR app = App(...)
└── tools.py          # Optional: custom tool functions
```

## Setup

```bash
uv venv --python "python3.11" ".venv" && source .venv/bin/activate
uv sync  # or: pip install google-adk
```

Environment: `GOOGLE_API_KEY=...` in `.env` or export.

## CLI Commands

```bash
adk run my_agent/           # Interactive CLI
adk web my_agent/           # Web UI (dev)
adk api_server my_agent/    # FastAPI server (production)
adk eval my_agent/ eval.json  # Run evaluations
adk deploy cloud_run --project PROJECT --region REGION my_agent/
```

---

## Agents

### LlmAgent (alias: Agent)

```python
from google.adk.agents import Agent

root_agent = Agent(
    name="my_agent",              # Valid Python identifier
    model="gemini-2.5-flash",     # Or gemini-2.5-pro
    description="What this agent does.",  # Critical for multi-agent routing
    instruction="System prompt.",         # String or Callable[[ReadonlyContext], str]
    tools=[my_function],                  # List of functions or tool objects
    sub_agents=[],                        # Child agents
    output_key="result",                  # Store output in state["result"]
    output_schema=PydanticModel,          # Structured output
    include_contents="default",           # "default" | "none"
    before_agent_callback=fn,             # (CallbackContext) -> Optional[Content]
    after_agent_callback=fn,
    before_tool_callback=fn,              # (tool, args, tool_context) -> Optional[dict]
    after_tool_callback=fn,               # (tool, args, tool_context, response) -> Optional[dict]
)
```

### Dynamic Instruction

```python
from google.adk.agents.readonly_context import ReadonlyContext

def my_instruction(ctx: ReadonlyContext) -> str:
    name = ctx.state.get("user_name", "user")
    return f"Help {name} with their tasks."
```

### Workflow Agents

```python
from google.adk.agents import SequentialAgent, ParallelAgent, LoopAgent
from google.adk.tools import exit_loop

# Sequential: run agents in order
pipeline = SequentialAgent(name="pipeline", sub_agents=[agent_a, agent_b])

# Parallel: run agents concurrently
fanout = ParallelAgent(name="fanout", sub_agents=[agent_a, agent_b])

# Loop: repeat until exit_loop called or max_iterations
loop = LoopAgent(name="loop", sub_agents=[refiner], max_iterations=5)
# Give refiner the exit_loop tool: tools=[exit_loop]
```

### Multi-Agent (LLM-Routed)

```python
coordinator = Agent(
    name="coordinator",
    model="gemini-2.5-flash",
    instruction="Route requests to specialists.",
    sub_agents=[greeter, researcher, writer],  # Model picks based on description
)
```

---

## Tools

### Function Tool (Auto-Converted)

```python
def get_weather(city: str) -> dict:
    """Gets weather for a city.

    Args:
        city: City name.
    """
    return {"temp": "25C", "condition": "sunny"}

agent = Agent(name="a", model="gemini-2.5-flash", tools=[get_weather])
```

Requirements: docstring (becomes description), type hints (becomes schema), Args section.

### ToolContext (State Access in Tools)

```python
from google.adk.tools.tool_context import ToolContext

def save_pref(key: str, value: str, tool_context: ToolContext) -> str:
    """Saves a preference. Args: key: Pref key. value: Pref value."""
    tool_context.state[key] = value
    return f"Saved {key}={value}"
```

`tool_context` is injected automatically — do NOT document it in Args.

### MCP Tools

```bash
pip install google-adk[mcp]
```

```python
from google.adk.tools.mcp_tool.mcp_toolset import MCPToolset
from mcp import StdioServerParameters

toolset = MCPToolset(
    connection_params=StdioServerParameters(
        command="npx", args=["-y", "@notionhq/notion-mcp-server"],
        env={"NOTION_API_KEY": "key"},
    ),
    tool_filter=["search", "create_page"],  # Optional filtering
)
agent = Agent(name="a", model="gemini-2.5-flash", tools=[toolset])
```

### OpenAPI Tools

```python
from google.adk.tools.openapi_tool.openapi_toolset import OpenAPIToolset

toolset = OpenAPIToolset(
    spec_str=open("spec.yaml").read(),
    spec_str_type="yaml",
)
```

### Built-in Tools

```python
from google.adk.tools import google_search, load_memory, preload_memory, exit_loop, transfer_to_agent
```

---

## Sessions & State

```python
from google.adk.sessions import InMemorySessionService, DatabaseSessionService
from google.adk.sessions.sqlite_session_service import SqliteSessionService  # Direct import
from google.adk.runners import Runner

runner = Runner(agent=agent, session_service=InMemorySessionService(), app_name="app")
session = await session_service.create_session(app_name="app", user_id="u1")
```

State prefixes: `(none)` = session, `app:` = cross-session app, `user:` = cross-session user, `temp:` = current invocation only.

---

## Memory

```python
from google.adk.memory import InMemoryMemoryService

runner = Runner(
    agent=agent,
    session_service=session_service,
    memory_service=InMemoryMemoryService(),
    app_name="app",
)
```

Use `load_memory` tool for on-demand recall, `preload_memory` for automatic.

---

## Callbacks

```python
from google.adk.agents.callback_context import CallbackContext
from google.genai import types
from typing import Optional

def before_agent(ctx: CallbackContext) -> Optional[types.Content]:
    if not ctx.state.get("authorized"):
        return types.Content(parts=[types.Part(text="Unauthorized.")])
    return None  # Proceed

def before_tool(tool, args: dict, tool_context) -> Optional[dict]:
    if tool.name == "delete" and not tool_context.state.get("admin"):
        return {"error": "Admin only."}
    return None  # Proceed
```

---

## App Pattern (Plugins + Compaction)

```python
from google.adk.apps import App
from google.adk.plugins import ContextFilterPlugin

app = App(
    name="my_app",
    root_agent=root_agent,
    plugins=[ContextFilterPlugin(num_invocations_to_keep=5)],
)
```

When both `root_agent` and `app` exist in agent.py, CLI uses `app`.

---

## Evaluation

```json
[{
  "name": "test_case",
  "data": [{
    "query": "What's the weather in NYC?",
    "expected_tool_use": [{"tool_name": "get_weather", "tool_input": {"city": "New York"}}],
    "reference": "Sunny, 25°C"
  }]
}]
```

```bash
adk eval my_agent/ eval_set.json
```

---

## Deployment

### Cloud Run

```bash
adk deploy cloud_run --project PROJECT --region us-central1 --service_name my-agent my_agent/
```

### Dockerfile

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . .
RUN pip install google-adk
EXPOSE 8080
CMD ["adk", "api_server", "--host", "0.0.0.0", "--port", "8080", "my_agent/"]
```

### Vertex AI Agent Engine

```bash
adk deploy agent_engine --project PROJECT --region us-central1 my_agent/
```

---

## A2A (Agent-to-Agent)

```python
from google.adk.agents.remote_a2a_agent import RemoteA2aAgent
from google.adk.a2a.utils.agent_to_a2a import to_a2a

# Consume a remote A2A agent
remote = RemoteA2aAgent(
    name="service",
    description="Remote service.",
    agent_card="http://service:8080/.well-known/agent.json",
)
coordinator = Agent(name="coord", model="gemini-2.5-flash", sub_agents=[remote])

# Expose an agent as A2A server (returns Starlette app)
app = to_a2a(agent, host="0.0.0.0", port=8000, protocol="http")
# Run with: uvicorn module:app --host 0.0.0.0 --port 8000
```

---

## Streaming

```python
# Async streaming (text)
async for event in runner.run_async(session_id=sid, user_id=uid, new_message=msg):
    print(event.content.parts[0].text if event.content else "")

# Live streaming (audio) — uses Gemini Live API
async for event in runner.run_live(session_id=sid, user_id=uid, live_request_queue=queue, run_config=config):
    pass
```

---

## Models

| Model | Best For |
|-------|----------|
| `gemini-2.5-flash` | Fast, cost-effective (default) |
| `gemini-2.5-pro` | Complex reasoning |
| `gemini-2.0-flash` | Legacy |

### Non-Gemini (via LiteLLM)

```bash
pip install google-adk[extensions]
```

```python
from google.adk.models.lite_llm import LiteLlm

agent = Agent(name="a", model=LiteLlm(model="anthropic/claude-sonnet-4-20250514"), instruction="...")
agent = Agent(name="b", model=LiteLlm(model="openai/gpt-4o"), instruction="...")
agent = Agent(name="c", model=LiteLlm(model="vertex_ai/claude-3-7-sonnet@20250219"), instruction="...")
```

Set provider env vars: `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `VERTEXAI_PROJECT`/`VERTEXAI_LOCATION`.

---

## Artifacts

```python
from google.adk.artifacts.in_memory_artifact_service import InMemoryArtifactService

runner = Runner(agent=agent, session_service=svc, artifact_service=InMemoryArtifactService(), app_name="app")
```

In tools: `tool_context.save_artifact(filename="f.png", artifact=types.Part(...))` / `tool_context.load_artifact(filename="f.png")`

Production: `FileArtifactService(base_dir="./data")` or `GcsArtifactService(bucket_name="bucket")`.

---

## Code Executors

```python
from google.adk.code_executors import BuiltInCodeExecutor, ContainerCodeExecutor, VertexAiCodeExecutor

agent = Agent(name="coder", model="gemini-2.5-flash", instruction="...", code_executor=BuiltInCodeExecutor())
```

| Executor | Isolation | Install |
|----------|-----------|---------|
| `BuiltInCodeExecutor` | Gemini sandbox | `google-adk` |
| `UnsafeLocalCodeExecutor` | None | `google-adk` |
| `ContainerCodeExecutor` | Docker | `google-adk[extensions]` |
| `VertexAiCodeExecutor` | Google Cloud | `google-adk[extensions]` |
| `GkeCodeExecutor` | Kubernetes | `google-adk[extensions]` |

---

## Built-in Tools

```python
from google.adk.tools import (
    google_search, exit_loop, load_memory, preload_memory, load_artifacts,
    get_user_choice, transfer_to_agent, url_context, google_maps_grounding,
    LongRunningFunctionTool, VertexAiSearchTool,
)
```

| Tool | Purpose |
|------|---------|
| `google_search` | Web search |
| `url_context` | Fetch/read web pages |
| `load_memory` / `preload_memory` | Recall past conversations |
| `load_artifacts` | View saved files |
| `exit_loop` | Break out of LoopAgent |
| `transfer_to_agent` | Explicit agent transfer |
| `get_user_choice` | Prompt user to choose |
| `google_maps_grounding` | Ground with Maps data |
| `LongRunningFunctionTool(func=fn)` | Wrap slow functions |
| `VertexAiSearchTool(data_store_id=...)` | Vertex AI Search |

---

## Authentication

### AuthCredential Types

```python
from google.adk.auth import AuthCredential, AuthCredentialTypes, OAuth2Auth
from google.adk.auth.auth_credential import HttpAuth, HttpCredentials, ServiceAccount, ServiceAccountCredential

# API Key
cred = AuthCredential(auth_type=AuthCredentialTypes.API_KEY, api_key="sk-xxx")

# Bearer Token
cred = AuthCredential(
    auth_type=AuthCredentialTypes.HTTP,
    http=HttpAuth(scheme="bearer", credentials=HttpCredentials(token="eyJ...")),
)

# OAuth2
cred = AuthCredential(
    auth_type=AuthCredentialTypes.OAUTH2,
    oauth2=OAuth2Auth(client_id="id", client_secret="secret"),
)

# Service Account (ADC)
cred = AuthCredential(
    auth_type=AuthCredentialTypes.SERVICE_ACCOUNT,
    service_account=ServiceAccount(use_default_credential=True, scopes=["https://www.googleapis.com/auth/cloud-platform"]),
)
```

### Auth Helpers

```python
from google.adk.tools.openapi_tool.auth.auth_helpers import token_to_scheme_credential, service_account_scheme_credential

# API Key in header → returns (AuthScheme, AuthCredential)
scheme, cred = token_to_scheme_credential("apikey", "header", "X-API-Key", "value")

# Bearer token
scheme, cred = token_to_scheme_credential("oauth2Token", "header", "Authorization", "token")

# Service Account
scheme, cred = service_account_scheme_credential(ServiceAccount(use_default_credential=True, scopes=[...]))
```

### With OpenAPIToolset

```python
from google.adk.tools.openapi_tool.openapi_spec_parser.openapi_toolset import OpenAPIToolset

toolset = OpenAPIToolset(
    spec_str=spec, spec_str_type="yaml",
    auth_scheme=scheme, auth_credential=cred,
)
agent = Agent(name="a", model="gemini-2.5-flash", tools=[*toolset.get_tools()])
```

### Credential Services (Experimental)

```python
from google.adk.auth.credential_service.in_memory_credential_service import InMemoryCredentialService
from google.adk.auth.credential_service.session_state_credential_service import SessionStateCredentialService
```

| Service | Persistence |
|---------|------------|
| `InMemoryCredentialService` | RAM only |
| `SessionStateCredentialService` | Session state |

---

## Key Conventions

- Agent directory: `__init__.py` with `from . import agent`, `agent.py` with `root_agent`
- Tool functions: must have docstring + type hints + Args section
- `description` on agents is critical — it's how parent agents route
- `output_key` stores agent output in state for downstream agents
- `include_contents="none"` gives agent fresh context (only instruction + current input)
- State prefixes: `app:`, `user:`, `temp:` for different scopes
- Use `uv` for package management (not pip/venv directly)
- Python 3.11+ recommended for best performance
