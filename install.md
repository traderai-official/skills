# Install Trader.AI

Steps for an AI agent that a user has asked to install Trader.AI in the client it is running in. People can follow the same steps by hand.

Trader.AI has two parts:

- **Agent skills**: the instruction files in this repository (`skills/`). They are the only files downloaded.
- **MCP server** `https://trader.ai/api/mcp`: a hosted endpoint. Nothing is installed for it; the client only records the address. Sign-in is OAuth in the user's browser.

A plugin or extension install sets up both. A skills-only install does not connect the MCP server, so the address must be added as well.

## What these steps do and don't do

- They install all three skills at user level (every project) with the commands below. The flags shown skip the installers' selection menus, so the user is not asked to pick skills or agents.
- They don't skip or pre-approve the client's own prompts. When a command asks the user to confirm an install, or the client asks to approve a command or tool call, the user answers it.
- Sign-in happens only in the user's browser. Nobody types a password, API key, token or one-time code into the chat.
- If Trader.AI is already installed, update it rather than installing a second copy.
- If the agent can't run commands, it shows the user the command for their client to paste.

## Step 1: Install

Use the first option that works.

### Option 1: one command for every detected client

```
npx -y plugins add traderai-official/skills --yes
```

This finds the supported AI clients on this machine (for example Claude Code, Cursor, Codex) and installs the plugin, skills plus MCP address, into each at user level.

### Option 2: the client's own installer

| Client | Command |
|---|---|
| Claude Code | `claude plugin marketplace add traderai-official/skills`, then `claude plugin install trader-ai@trader-ai`. Then run `/reload-plugins` or restart the session. |
| Gemini CLI | `gemini extensions install https://github.com/traderai-official/skills --auto-update`. Gemini CLI asks the user to confirm the install. Google no longer lets free and Google One accounts sign in to Gemini CLI; those users can use Gemini on the web instead. |
| OpenClaw | `openclaw mcp add trader-ai --url https://trader.ai/api/mcp --transport streamable-http --auth oauth` (needs a recent OpenClaw). This adds the MCP server only; add the skills with option 3. |
| Codex | `codex mcp add trader-ai --url https://trader.ai/api/mcp`, then add the skills with option 3. Codex starts the sign-in right after adding the server. |

### Option 3: skills plus the MCP address

```
npx -y skills add traderai-official/skills --skill '*' -g -a <agent> -y
```

`<agent>` is the client's name in the [skills agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md), for example `claude-code`, `cursor`, `codex` or `gemini-cli`. Then add the MCP address, unless option 2 already did:

| Client | Add the MCP server |
|---|---|
| Claude Code | `claude mcp add --scope user --transport http trader-ai https://trader.ai/api/mcp` |
| Codex | `codex mcp add trader-ai --url https://trader.ai/api/mcp` |
| Cursor | add to `~/.cursor/mcp.json`: `{ "mcpServers": { "trader-ai": { "url": "https://trader.ai/api/mcp" } } }` |
| Gemini CLI | add to `~/.gemini/settings.json`: `{ "mcpServers": { "trader-ai": { "httpUrl": "https://trader.ai/api/mcp" } } }` |
| Other clients | add a Streamable HTTP MCP server named `trader-ai` with the URL `https://trader.ai/api/mcp` |

When editing a config file, merge the entry in and keep the servers that are already there.

### Web and desktop apps

ChatGPT, Claude (claude.ai, Desktop, mobile), Gemini and Grok are set up in their settings, not from a terminal. Point the user to the step-by-step guide at <https://trader.ai/mcp>.

## Step 2: Sign in

Tell the user what happens next:

1. A Trader.AI page opens in the browser. They sign in with an email code or a password; a new email address gets an account.
2. A page titled "Connect" followed by the client's name lists what the client may do in their account. They click **Allow** or **Deny**.
3. They can disconnect the client at any time in their Trader.AI account settings.

Start sign-in:

| Client | How |
|---|---|
| Claude Code | run `/mcp`, choose `trader-ai`, then authenticate |
| Gemini CLI | run `/mcp auth trader-ai` |
| OpenClaw | `openclaw mcp login trader-ai` |
| Codex | starts by itself after `codex mcp add`; to sign in again, run `codex mcp login trader-ai` |
| Cursor and others | sign-in starts from the client's MCP settings or on the first Trader.AI tool call |

Wait until the user says sign-in is done before calling Trader.AI tools.

## Step 3: Check it works

Call `backtest_options_get`, which only reads. If it returns symbols and timeframes, Trader.AI is ready. Suggest a first prompt, for example "Write a trend strategy for gold on the 1h chart and backtest it with Trader.AI."

If it fails with an authorization error, repeat Step 2. If no Trader.AI tools appear, restart the client; if they are still missing, the MCP address was not added, so add it as in option 3.

Help: <https://trader.ai/contact>
