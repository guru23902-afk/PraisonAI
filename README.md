# PraisonAI

**AI agents that run on your own computers, even fully offline.**

A multi-agent AI framework with Python, TypeScript, and Rust SDKs — built for production, designed to stay lightweight.

---

## What's inside

| Package | Install | Purpose |
|---------|---------|---------|
| **[praisonaiagents](src/praisonai-agents/)** | `pip install praisonaiagents` | Lightweight Python core: agents, tools, memory, workflows |
| **[praisonai](src/praisonai/)** | `pip install praisonai` | Full Python bundle: CLI, bots, dashboard, integrations |
| **[praisonai-code](src/praisonai-code/)** | `pip install praisonai-code` | Agentic terminal CLI (`run`, `chat`, `code`) |
| **[praisonai-bot](src/praisonai-bot/)** | `pip install "praisonai-bot[gateway,bot]"` | Telegram, Discord, Slack, WhatsApp bots |
| **[praisonai-train](src/praisonai-train/)** | `pip install "praisonai-train[llm]"` | LLM fine-tuning and agent training |
| **[praisonai-browser](src/praisonai-browser/)** | `pip install praisonai-browser` | Browser automation |
| **[praisonai-mcp](src/praisonai-mcp/)** | `pip install praisonai-mcp` | MCP server host — connect to Cursor, Claude Desktop |
| **[praisonai-sandbox](src/praisonai-sandbox/)** | `pip install praisonai-sandbox` | Isolated execution backends |
| **[praisonai-deploy](src/praisonai-deploy/)** | `pip install praisonai-deploy` | Deployment providers |
| **[praisonai (npm)](src/praisonai-ts/)** | `npm install praisonai` | TypeScript / Node.js SDK |
| **[praisonai (Rust)](src/praisonai-rust/)** | `cargo add praisonai` | Rust SDK — zero-cost, async-first |

---

## Quick start

### Python

```bash
pip install praisonaiagents
export OPENAI_API_KEY="your-api-key"
```

```python
from praisonaiagents import Agent

agent = Agent(instructions="You are a helpful assistant.")
print(agent.start("Why do some companies keep data on their own servers?"))
```

### Run fully offline (no API key)

```bash
ollama pull llama3.2
pip install praisonai
```

```python
from praisonai import Agent

agent = Agent(instructions="You are a helpful assistant.", model="ollama/llama3.2")
print(agent.start("Why is the sky blue?"))
```

### TypeScript / Node.js

```bash
npm install praisonai
export OPENAI_API_KEY="your-api-key"
```

```typescript
import { Agent } from 'praisonai';

const agent = new Agent({ instructions: "You are a helpful assistant." });
const response = await agent.chat("Hello!");
console.log(response);
```

### Rust

```bash
cargo add praisonai tokio
export OPENAI_API_KEY="your-api-key"
```

```rust
use praisonai::Agent;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let agent = Agent::simple("You are a helpful assistant.")?;
    let response = agent.chat("Hello!").await?;
    println!("{}", response);
    Ok(())
}
```

---

## Add a tool

Any typed Python function with a docstring becomes a tool automatically.

```python
from praisonaiagents import Agent

def get_weather(city: str) -> str:
    """Return the current weather for a city."""
    return f"It is sunny and 22°C in {city}."

agent = Agent(instructions="Answer weather questions.", tools=[get_weather])
print(agent.start("What's the weather in Paris?"))
```

---

## Multi-agent workflows

```python
from praisonaiagents import Agent, Task, Agents

researcher = Agent(name="Researcher", instructions="Research the topic thoroughly.")
writer = Agent(name="Writer", instructions="Write a clear, engaging article.")

task1 = Task(description="Research recent advances in quantum computing.", agent=researcher)
task2 = Task(description="Write a 300-word article based on the research.", agent=writer)

team = Agents(agents=[researcher, writer], tasks=[task1, task2])
team.start()
```

---

## Supported models

Pass any `provider/model` string — routing is handled via [litellm](https://github.com/BerriAI/litellm).

| Provider | Example |
|----------|---------|
| OpenAI | `model="gpt-4o-mini"` |
| Anthropic | `model="anthropic/claude-sonnet-4-5"` |
| Google | `model="gemini/gemini-1.5-flash"` |
| Ollama (local) | `model="ollama/llama3.2"` |
| vLLM (local) | `model="hosted_vllm/my-model"` |
| LM Studio | `model="lm_studio/my-model"` |

For providers other than OpenAI, install the LLM extra: `pip install "praisonaiagents[llm]"`.

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│               praisonai  (Wrapper)                  │
│    CLI • Bots • Dashboard • Integrations            │
├──────────────┬──────────────┬────────────────────────┤
│ praisonai    │ praisonai    │ praisonai-train        │
│ -code        │ -bot         │ -browser  -mcp         │
│ Terminal CLI │ Bots/Gateway │ -sandbox  -deploy      │
├──────────────┴──────────────┴────────────────────────┤
│           praisonaiagents  (Core SDK)                │
│  Protocols • Hooks • Adapters • Base Classes        │
└─────────────────────────────────────────────────────┘
         │                        │
   praisonai-ts              praisonai-rust
   (TypeScript SDK)          (Rust SDK)
```

The core (`praisonaiagents`) holds only protocols, hooks, and adapters — no heavy implementations. Each upper tier depends only downward; `praisonai-code` never imports the wrapper.

---

## Bot deployment

Connect your agent to Telegram, Discord, Slack, or WhatsApp in a few lines.

```bash
pip install "praisonai-bot[gateway,bot]"
praisonai-bot onboard
```

```python
from praisonai_bot.bots import Bot
from praisonaiagents import Agent

agent = Agent(instructions="Be a helpful assistant.")
bot = Bot("telegram", agent=agent)
bot.run()
```

---

## MCP integration

Expose your agents and tools inside Cursor, Claude Desktop, or any MCP client.

```bash
pip install praisonai-mcp
praisonai-mcp connect cursor
```

---

## Memory and sessions

```python
from praisonaiagents import Agent, MemoryConfig

agent = Agent(
    instructions="You are a helpful assistant.",
    memory=MemoryConfig(auto_save="my_session"),
)
```

---

## Configuration

Every feature runs three ways: **Python API, CLI, and YAML**.

```bash
# CLI
praisonai agent run --name "assistant" --prompt "Hello"
praisonai workflow run --file workflow.yaml
praisonai serve --port 8000
```

```yaml
# agents.yaml
agents:
  - name: assistant
    instructions: You are a helpful assistant.
    llm: gpt-4o-mini
```

---

## Repository layout

```
src/
├── praisonai-agents/     # Python core SDK
├── praisonai/            # Python wrapper (CLI, dashboard, integrations)
├── praisonai-code/       # Agentic terminal CLI
├── praisonai-bot/        # Bots and gateway
├── praisonai-train/      # Fine-tuning and agent training
├── praisonai-browser/    # Browser automation
├── praisonai-mcp/        # MCP server host
├── praisonai-sandbox/    # Isolated execution backends
├── praisonai-deploy/     # Deployment providers
├── praisonai-ts/         # TypeScript / Node.js SDK
├── praisonai-rust/       # Rust SDK
├── praisonai-desktop/    # Desktop app
└── praisonai-mobile/     # Mobile app (React Native)
examples/
├── python/               # Python examples
├── yaml/                 # YAML configuration examples
├── js/                   # JavaScript / TypeScript examples
└── cookbooks/            # End-to-end recipes
docker/                   # Docker and docker-compose files
```

---

## Development

```bash
# Python core
cd src/praisonai-agents
pip install -e ".[dev]"
pytest tests/unit/

# TypeScript SDK
cd src/praisonai-ts
npm install && npm run build && npm test

# Rust SDK
cd src/praisonai-rust
cargo test --workspace
```

See each package's `AGENTS.md` for detailed contribution guidelines.

---

## Links

- **Docs:** [praison.ai/docs](https://praison.ai/docs)
- **Issues:** [github.com/MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI/issues)
- **npm mirror:** [github.com/MervinPraison/praisonai-js](https://github.com/MervinPraison/praisonai-js)
- **Tools:** [github.com/MervinPraison/PraisonAI-Tools](https://github.com/MervinPraison/PraisonAI-Tools)
- **Plugins:** [github.com/MervinPraison/PraisonAI-Plugins](https://github.com/MervinPraison/PraisonAI-Plugins)
