# MyBrain MCP

[myBrain](https://mybrain.ai) is your personal knowledge base: everything you upload,
link, record or write becomes a knowledge graph you can search, explore and reason
over. This repository is the public home of the **MCP server entry** and of the files
that teach an AI agent how to use your brain well.

| Endpoint | Transport | Auth |
|----------|-----------|------|
| `https://mcp.mybrain.ai/mcp/` | Streamable HTTP | OAuth 2.1 sign-in, or `Authorization: Bearer <MCP API key>` |

Keep the trailing slash in the URL.

Clients that support OAuth (claude.ai, ChatGPT, Claude Code) need only the URL: they
open the myBrain sign-in, you choose what to grant on the consent page, and the client
receives its own token. Every other client uses an MCP API key, created in myBrain:
**Settings → Connected Apps → MCP Integrations**.

Both carry scopes: `mcp:read` (search and read tools), `mcp:write` (add sources,
approve, import memories), `mcp:orchestrator` (`ask_mybrain`). Signed-in apps and API
keys are listed in the same Settings page, and revoking one there cuts its access
immediately.

## Claude plugin

The [`plugins/mybrain`](plugins/mybrain) plugin bundles the connector and the `mybrain`
skill, so Claude knows when and how to use your brain. Install it from the Claude
directory, or in Claude Code:

```bash
claude plugin marketplace add mybrain-ai/mcp
claude plugin install mybrain@mybrain
```

then run `/mcp` and choose Authenticate for `mybrain`. The plugin uses the same server
URL as the connector below, so you see one set of tools if you have both. Its tools are
named `mcp__plugin_mybrain_mybrain__*`.

## Connect

**claude.ai** (also used by the Claude desktop and mobile apps): Settings → Connectors →
**Add custom connector**, paste `https://mcp.mybrain.ai/mcp/` and sign in to myBrain.

**ChatGPT** (plans with Developer mode): Settings → Apps & Connectors → Advanced
settings → turn on **Developer mode**, then **Create** a connector with the URL
`https://mcp.mybrain.ai/mcp/` and authentication **OAuth**, and sign in to myBrain.

**Claude Code**, signing in:

```bash
claude mcp add --transport http mybrain https://mcp.mybrain.ai/mcp/
claude mcp login mybrain   # or /mcp inside a session
```

or with an API key:

```bash
claude mcp add --transport http mybrain https://mcp.mybrain.ai/mcp/ --header "Authorization: Bearer YOUR_MCP_API_KEY"
```

**Claude Desktop (config file), Cursor, VS Code** (`mcpServers` in the client config):

```json
{
  "mcpServers": {
    "mybrain": {
      "url": "https://mcp.mybrain.ai/mcp/",
      "headers": { "Authorization": "Bearer YOUR_MCP_API_KEY" }
    }
  }
}
```

## Teach your agent to use it

Connecting the server is not enough. The agent also has to know *when* to search your
brain instead of asking you, which tool is the cheap one, and that every write becomes
a source pending your approval. Pick what fits your client:

| File | Use |
|------|-----|
| [`skill/mybrain/SKILL.md`](skill/mybrain/SKILL.md) | Claude Code skill. Copy the `skill/mybrain/` folder into `~/.claude/skills/` (personal) or `<project>/.claude/skills/` (project). |
| [`templates/CLAUDE.md`](templates/CLAUDE.md) | Block to paste into a project or global `CLAUDE.md`. |
| [`templates/AGENTS.md`](templates/AGENTS.md) | Same guidance for clients that read `AGENTS.md` (Codex, Cursor, others). |

All three assume the server is connected as `mybrain` (tool names `mcp__mybrain__*`
in Claude Code); the skill also names the plugin's tools (`mcp__plugin_mybrain_mybrain__*`).
The plugin above already ships the skill.

## Tools

Read (`mcp:read`): `recall_memories`, `list_memories`, `search_user_knowledge`,
`search_passages`, `read_source_passages`, `search_knowledge`, `search_sources`,
`list_sources`, `explore_node`, `trace_path`, `get_knowledge_overview`,
`list_knowledge_fields`, `get_knowledge_node`, `get_related_concepts`,
`list_chat_threads`, `get_chat_history`, `get_suggested_questions`,
`get_ingestion_status`, `get_usage_summary`, and `list_skills` / `get_skill` for the
procedures you wrote in myBrain (each skill you serve to agents is also an MCP prompt).

Write (`mcp:write`): `add_source_text`, `add_source_url`, `add_source_youtube`,
`approve_source`, `import_memories`, `propose_skill`. New sources wait for your approval
by default; the agent adds one at once, or approves a pending one, only when you ask it
to. Memory imports and proposed skills always wait for your approval in the myBrain app.

Ask (`mcp:orchestrator`): `ask_mybrain`, a full answer synthesized over your brain with
citations. It is rate limited and spends your plan quota. An AI model writes the answer:
in Private mode (the default), a model myBrain runs on its own infrastructure; in Public
mode, the OpenAI, Anthropic or Google model you choose in myBrain, run by that provider.
See [Who writes `ask_mybrain` answers](plugins/mybrain/README.md#who-writes-ask_mybrain-answers).

## Registry

[`server.json`](server.json) is the manifest published to the
[official MCP Registry](https://registry.modelcontextprotocol.io/) as
`io.github.mybrain-ai/mcp`.

Publishing (maintainers only) needs an **Owner** of the `mybrain-ai` org. The
interactive `mcp-publisher login github` only grants the personal namespace
([registry#1468](https://github.com/modelcontextprotocol/registry/issues/1468)); log in
with a PAT instead (classic with `read:org`, or fine-grained with "Organization →
Members → Read-only"), on `mcp-publisher` 1.8.1 or newer:

```bash
./mcp-publisher login github --token "$GH_PAT"
./mcp-publisher publish
```

A published version is immutable, so every change to `server.json` ships with a new
`version`.

## License

The files in this repository are released under the [MIT License](LICENSE). See
[TRADEMARKS.md](TRADEMARKS.md) for the marks. The myBrain service and the server
code behind `mcp.mybrain.ai` are not part of this repository.
