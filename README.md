# Memori – Persistent Memory for AI Agents

**Memory from what agents do, not just what they say.**

Memori is an open-source, LLM-agnostic memory layer that enables AI agents to remember conversations, actions, decisions, tool calls, and outcomes across sessions.

It integrates seamlessly with your existing software and infrastructure without requiring changes to your application architecture. Memori is compatible with different LLMs, datastores, and agent frameworks.

## ✨ Why Memori?

- **Persistent Memory:** Retain context across multiple conversations and sessions.
- **Agent-Native Memory:** Capture not only conversations but also tool calls, decisions, and execution outcomes.
- **LLM Agnostic:** Works with multiple LLM providers.
- **Framework Agnostic:** Supports popular agent frameworks.
- **Flexible Storage:** Use Memori Cloud or connect your own database.
- **Background Processing:** Memory augmentation happens in the background without adding latency to the main interaction.
- **Easy Integration:** Integrate through SDKs, plugins, or MCP.

## 🚀 Getting Started

Choose the deployment option that best fits your needs.

### 1. Memori Cloud

**Zero configuration. Start building in minutes.**

1. Sign up at [Memori Cloud](https://app.memorilabs.ai/).
2. Generate your Memori API key.
3. Set your API keys as environment variables.
4. Integrate the Memori SDK into your application.

```bash
export MEMORI_API_KEY=your_memori_api_key
export OPENAI_API_KEY=your_openai_api_key
```

Documentation: [Memori Cloud Docs](https://memorilabs.ai/docs/memori-cloud/)

### 2. Installation

Memori provides SDKs for both Python and TypeScript.

| SDK | Installation |
|---|---|
| Python | `pip install memori` |
| TypeScript | `npm install memori` |

Refer to the official documentation for SDK-specific quickstarts and examples.

- [Python SDK](https://memorilabs.ai/docs/)
- [TypeScript SDK](https://memorilabs.ai/docs/)

### 3. Use Your Own Database (BYODB)

Memori also supports Bring Your Own Database (BYODB), allowing you to use your existing database infrastructure.

Documentation: [Memori BYODB](https://memorilabs.ai/docs/memori-byodb/)

For disposable development databases, explore the [TiDB Zero provisioning guide](https://memorilabs.ai/docs/memori-byodb/databases/tidb.mdx).

## 🧠 Explore Your Memories

The Memori Dashboard provides tools to manage and understand your AI agent's memory.

Available features:

- **Memories:** View stored memories and contextual information.
- **Analytics:** Monitor memory usage and performance.
- **Playground:** Experiment with memory and retrieval.
- **API Keys:** Manage your API credentials.

Dashboard: [app.memorilabs.ai](https://app.memorilabs.ai/)

## 📊 LoCoMo Benchmark

Memori was evaluated using the LoCoMo benchmark for long-conversation memory.

### Performance Results

| Metric | Memori Performance |
|---|---:|
| Overall Accuracy | 87% |
| Average Tokens per Query | 721 |
| Context Footprint | 2.8% of full-context prompting |

According to the reported benchmark results, Memori:

- Outperformed Zep, LangMem, and Mem0 in the evaluated comparison.
- Reduced prompt size by approximately 67% compared with Zep.
- Reduced context cost by more than 36× compared with full-context prompting.

For more information:

- Benchmark Overview
- Benchmark Results
- Research Paper

## 🔌 Integrations

Memori supports multiple ways to integrate persistent memory into your AI applications.

### 1. OpenClaw – Persistent Memory for Your Gateway

OpenClaw agents normally lose their context between sessions.

The Memori OpenClaw plugin solves this by automatically capturing structured memories after each interaction, including:

- Conversations
- Tool calls
- Decisions
- Execution outcomes

It integrates with the OpenClaw lifecycle and provides agent-controlled memory retrieval.

**Installation:**

```bash
openclaw plugins install @memorilabs/openclaw-memori

openclaw plugins enable openclaw-memori
```

**Initialize Memori:**

```bash
openclaw memori init \
  --api-key "YOUR_MEMORI_API_KEY" \
  --entity-id "your-app-user-id" \
  --project-id "my-project"
```

Restart the gateway:

```bash
openclaw gateway restart
```

Documentation:
- OpenClaw Quickstart
- OpenClaw Architecture Overview

### 2. Hermes Agent – Persistent Memory Provider

Memori also provides a dedicated memory provider for Hermes Agent.

It captures completed conversations in the background and provides explicit memory retrieval tools:

- `memori_recall`
- `memori_recall_summary`

**Installation:**

```bash
pip install hermes-memori
hermes-memori install
```

Configure the memory provider:

```bash
hermes config set memory.provider memori
```

Set up environment variables:

```bash
HERMES_HOME="${HERMES_HOME:-$HOME/.hermes}"

mkdir -p "$HERMES_HOME"

echo "MEMORI_API_KEY=YOUR_MEMORI_API_KEY" >> "$HERMES_HOME/.env"

echo "MEMORI_ENTITY_ID=your-app-user-id" >> "$HERMES_HOME/.env"
```

`MEMORI_PROJECT_ID` is optional. When omitted, the provider uses Hermes' active project context.

Documentation:
- Hermes Quickstart
- Hermes Architecture Overview

### 3. MCP – Model Context Protocol

Memori supports MCP, allowing AI coding assistants to access persistent memory without requiring direct SDK integration.

Supported clients include:

- Claude Code
- Cursor
- Codex
- Warp
- Antigravity

**Example: Claude Code Integration**

```bash
claude mcp add --transport http memori https://api.memorilabs.ai/mcp/ \
  --header "X-Memori-API-Key: ${MEMORI_API_KEY}" \
  --header "X-Memori-Entity-Id: your_username" \
  --header "X-Memori-Process-Id: claude-code"
```

This enables agents to remember:

- Developer preferences
- Coding conventions
- Project architecture
- Previous decisions
- Team workflows
- Reviewer preferences

Documentation: MCP Client Setup Guide

## ⚙️ How Memori Works

Memori organizes memory using three levels of attribution.

| Level | Description |
|---|---|
| Entity | Represents a person, user, or other identifiable object. |
| Process | Represents an AI agent, application, or LLM interaction. |
| Session | Groups related interactions between an entity, process, and LLM. |

### Advanced Memory Augmentation

Memori enhances stored memories through structured information extraction.

It supports the following memory categories:

- Attributes
- Events
- Facts
- People
- Preferences
- Relationships
- Rules
- Skills

This allows agents to build contextual knowledge about users, projects, and their own execution history.

**Important:** Proper entity and process attribution is required for Memori to associate interactions with the correct memory context.

## 🤖 Supported LLM Providers

Memori supports the following LLM providers:

- OpenAI (Chat Completions and Responses API)
- Anthropic
- Amazon Bedrock
- DeepSeek
- Google Gemini
- Grok (xAI)

It supports synchronous, asynchronous, streamed, and unstreamed interactions.

## 🛠️ Supported Frameworks

- Agno
- LangChain
- Pydantic AI

## 🌐 Supported Platforms

- DeepSeek
- Nebius AI Studio

## 💻 Command Line Interface (CLI)

Memori provides a unified CLI for managing accounts, API keys, and quotas.

**Run the CLI:**

```bash
python -m memori
```

### Sign Up for Advanced Augmentation

```bash
python -m memori sign-up <email_address>
```

### Check Your Usage Quota

```bash
python -m memori quota
```

### Configure Your API Key

```bash
export MEMORI_API_KEY=your_api_key
```

The CLI checks environment variables first and then uses the `.env` file in the current directory for missing configuration values.

**Note:** Memori Advanced Augmentation is available free for developers, subject to usage limits. API keys provide increased quota limits.

## 📚 Examples and Resources

Explore additional examples and implementation guides through the Memori Cookbook.

- [Official Documentation](https://memorilabs.ai/docs/)
- [Memori Cloud](https://app.memorilabs.ai/)
- [Memori BYODB](https://memorilabs.ai/docs/memori-byodb/)
- [GitHub Repository](https://github.com/MemoriLabs/Memori)
- [Discord Community](https://discord.com/)
- [Issue Tracker](https://github.com/MemoriLabs/Memori/issues)

## 🏢 Memori Enterprise

Memori Enterprise is designed for organizations running production AI agents, especially high-volume workflows such as software development lifecycle (SDLC) automation.

### Enterprise Use Case

A major project management platform integrated Memori into its QA automation workflow to solve session amnesia and reduce repeated tool calls.

The reported results included:

- **$2.1 million in annual token-cost savings** from one QA automation workflow.
- Improved agent accuracy.
- Reduced execution latency.
- Reduced human review requirements.

The deployment used a secure private VPC environment.

For enterprise inquiries, contact:

**Email:** hello@memorilabs.ai

## 🤝 Contributing

Contributions from the open-source community are welcome!

You can contribute by:

- Improving documentation.
- Reporting bugs.
- Suggesting new features.
- Improving existing integrations.
- Submitting pull requests.

Please refer to the repository's Contributing Guidelines before submitting changes.

## 📄 License

Memori is licensed under the **Apache License 2.0**.

See the [LICENSE](LICENSE) file for more information.

---

<p align="center">
  **Built for AI agents that remember, learn, and improve over time.**
</p>
