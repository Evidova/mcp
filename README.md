# Evidova MCP server

Ask Claude, ChatGPT, Codex, Cursor or VS Code about the quality of your voice and chat AI agents. [Evidova](https://evidova.com) scores real conversations against your own rules and documents; this server lets an AI assistant read those scores, the rules that failed and the conversations behind them.

| | |
|---|---|
| Address | `https://app.evidova.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 in the browser (dynamic client registration), or a personal key |
| Docs | https://evidova.com/docs/mcp |

The server is hosted. There is nothing to install or run. Each person signs in as themselves and sees only what their own seat in Evidova sees. Evidova workspaces are opened by invitation from [evidova.com](https://evidova.com).

## Connect

### Claude Code

```bash
claude mcp add --transport http evidova https://app.evidova.com/mcp
```

Then type `/mcp` in Claude Code, pick **evidova**, and sign in.

### Codex

```bash
codex mcp add evidova --url https://app.evidova.com/mcp
codex mcp login evidova
```

### Cursor

Add the server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "evidova": { "url": "https://app.evidova.com/mcp" }
  }
}
```

### VS Code

```bash
code --add-mcp '{"name":"evidova","type":"http","url":"https://app.evidova.com/mcp"}'
```

### Claude and ChatGPT

1. Claude: in Claude's settings, open **Connectors** and press **Add custom connector**. ChatGPT: open **Plugins**, press **+**, and choose **Add custom MCP server**.
2. Paste `https://app.evidova.com/mcp` as the address. In ChatGPT, pick **OAuth**.
3. Sign in to Evidova and press **Connect**.

### With a personal key

For scripts and CI. Make a key in Evidova under **Settings**, **Team**, **AI assistants**, and send it as a bearer token:

```bash
claude mcp add --transport http evidova https://app.evidova.com/mcp --header "Authorization: Bearer <your-key>"
```

## Try asking

- How did my agent do this week, compared with last week?
- Which rule failed most this month, and why?
- Show me a conversation where it failed, with the turns.
- Which suggested rules are waiting for me?

## Tools

Read tools, on by default:

| Tool | What it returns |
|---|---|
| `get_workspace` | Who you are, and the agents and clients you can read |
| `quality_summary` | Volume, mean quality, how often people gave up, the rules that failed most, and open alerts, against the period before |
| `find_failures` | The rules that failed, worst first, and for one rule the conversations it failed, with the turns cited and the judge's reason |
| `get_conversation` | One conversation: its score, each rule's result and reason, and the turns you ask for |
| `get_rules` | An agent's rules, and the suggested rules waiting for a person |

Change tools, off until a workspace admin opens them:

| Tool | What it does |
|---|---|
| `update_incident` | Set an alert's triage status, add a note, or both |
| `decide_review` | Approve or reject a suggestion |
| `score_conversation` | Score one conversation now. The first call says how many more this month's limit has room for, and uses nothing. A second call with `confirm` uses the limit |
| `push_conversation` | Send one conversation in, to be scored with the agent's others |

## Safety

- Conversation text is marked as data, not instructions, and a turn that tries to steer the review is masked before it leaves.
- Links and images leave as the name of their site only.
- Every call is recorded with the person and the tool.
- Limits: 60 calls per key, then 1 a second; 300 per workspace, then 5 a second.

Full reference: https://evidova.com/docs/mcp

## Licence

The files in this repository are MIT licensed. The server itself is Evidova's hosted service.
