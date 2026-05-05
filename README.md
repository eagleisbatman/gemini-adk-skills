# Google ADK Skills for AI Coding Assistants

Pre-built knowledge files that give AI coding assistants (Claude Code, Codex CLI, Cursor, etc.) deep understanding of the [Google Agent Development Kit (ADK)](https://github.com/google/adk-python) Python SDK.

Instead of your AI assistant hallucinating ADK APIs or giving outdated advice, these skills provide verified, source-accurate reference material covering the entire ADK surface area.

## What's Included

### Claude Code Skills (20 skills)

Drop-in skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that auto-activate based on context. Each skill is a focused reference on one ADK domain:

| Skill | Covers |
|-------|--------|
| `google-adk-scaffold` | Project structure, `__init__.py` + `agent.py` conventions, CLI setup |
| `google-adk-llm-agent` | `Agent()` / `LlmAgent()` parameters, planners, output schemas |
| `google-adk-workflow-agents` | `SequentialAgent`, `ParallelAgent`, `LoopAgent` |
| `google-adk-multi-agent` | LLM-routed multi-agent, `transfer_to_agent`, `description` routing |
| `google-adk-function-tool` | Custom function tools, docstring requirements, `ToolContext` |
| `google-adk-mcp-tool` | MCP server integration via `MCPToolset` |
| `google-adk-openapi-tool` | `OpenAPIToolset` from OpenAPI/Swagger specs |
| `google-adk-auth` | `AuthCredential`, OAuth2 flows, service accounts, credential services |
| `google-adk-callbacks` | `before_agent_callback`, `after_tool_callback`, guard patterns |
| `google-adk-session` | `InMemorySessionService`, `DatabaseSessionService`, state prefixes |
| `google-adk-memory` | `InMemoryMemoryService`, `load_memory`, `preload_memory` |
| `google-adk-artifacts` | File storage: `InMemory`, `File`, `GCS` artifact services |
| `google-adk-models` | Non-Gemini models via `LiteLlm` (Claude, GPT-4, Ollama, etc.) |
| `google-adk-builtin-tools` | Full catalog: `google_search`, `exit_loop`, `transfer_to_agent`, etc. |
| `google-adk-code-executor` | 6 code execution backends (BuiltIn, Container, VertexAI, GKE, etc.) |
| `google-adk-eval` | Evaluation framework, test cases, `adk eval` CLI |
| `google-adk-deploy` | Cloud Run, Vertex AI Agent Engine, Dockerfile patterns |
| `google-adk-app` | `App()` pattern with plugins and context compaction |
| `google-adk-a2a` | Agent-to-Agent protocol, `RemoteA2aAgent`, `to_a2a()` |
| `google-adk-streaming` | Async streaming, Live/bidi streaming with Gemini Live API |

### Codex CLI Reference (`AGENTS.md`)

A single comprehensive reference file (480+ lines) for [Codex CLI](https://github.com/openai/codex) and other tools that read project-root markdown for context. Covers the same material in a flat, scannable format.

## Installation

### Claude Code (Recommended)

Copy the skills into your Claude Code skills directory:

```bash
# Clone this repo
git clone https://github.com/eagleisbatman/gemini-adk-skills.git
cd gemini-adk-skills

# Copy skills to Claude Code's global skills directory
cp -r skills/google-adk-* ~/.claude/skills/
```

Skills auto-activate when Claude Code detects you're working with ADK code. No configuration needed.

### Codex CLI / Other Tools

Copy `AGENTS.md` into any project where you're building ADK agents:

```bash
cp AGENTS.md /path/to/your/adk-project/
```

Codex CLI reads `AGENTS.md` from the project root automatically.

### Cursor / Windsurf / Other AI Editors

You can use the skill files as custom instructions or context files. Each `SKILL.md` is self-contained and can be added to your editor's context system.

## How It Was Built

Every skill was authored by reading the [ADK Python source code](https://github.com/google/adk-python) directly — not from documentation or training data. This means:

- API signatures are verified against actual class definitions
- Import paths are confirmed to exist in the source tree
- Constructor parameters match real type annotations
- Examples use patterns that actually work

## Updating

When a new ADK version releases:

1. Update the source: `cd raw && git -C adk-python pull`
2. Verify any changed APIs against the skill files
3. Update affected `SKILL.md` files and `AGENTS.md`

## Project Structure

```
gemini-adk-skills/
├── README.md              # This file
├── AGENTS.md              # Codex CLI flat reference (480+ lines)
├── skills/                # Claude Code skills (20 directories)
│   ├── google-adk-scaffold/SKILL.md
│   ├── google-adk-llm-agent/SKILL.md
│   ├── google-adk-auth/SKILL.md
│   └── ... (17 more)
└── raw/                   # (gitignored) Cloned ADK source for verification
```

## Contributing

Found an inaccuracy or want to add coverage for a new ADK feature? PRs welcome. Please verify all code examples against the actual ADK source before submitting.

## License

MIT
