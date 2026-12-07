# OnMyNod for AI assistants

[OnMyNod](https://onmynod.com) posts and schedules videos on YouTube, Instagram, Facebook and TikTok, with an approval
step before anything goes live. This repository holds the OnMyNod plugin for Claude Code and Codex: the OnMyNod MCP
server plus a skill that teaches the assistant how to post safely (a dry run first, your confirmation, then the post).

You need an OnMyNod account. Assistants work with a member's permissions in one workspace: they can upload, post,
schedule and check posts, but they cannot approve posts, change settings or manage members. Posts made through an
assistant wait for an admin's approval unless that is turned off.

MCP server address: `https://app.onmynod.com/mcp`

## Claude Code

```bash
claude plugin marketplace add onmynod-app/plugins
claude plugin install onmynod@onmynod
```

The plugin asks for an API key when it is installed (OnMyNod → Settings → API keys) and keeps it in your system
keychain.

Without the plugin, add only the MCP server and sign in from Claude Code (`/mcp`, then choose `onmynod`):

```bash
claude mcp add --transport http onmynod https://app.onmynod.com/mcp
```

## Codex

```bash
codex plugin marketplace add onmynod-app/plugins
```

Then install `onmynod`. The plugin reads your API key from the `ONMYNOD_API_KEY` environment variable. Or add only the
MCP server to `~/.codex/config.toml`:

```toml
[mcp_servers.onmynod]
url = "https://app.onmynod.com/mcp"
bearer_token_env_var = "ONMYNOD_API_KEY"
default_tools_approval_mode = "writes"
```

## claude.ai and ChatGPT

- **claude.ai** (web, desktop, mobile): Settings → Connectors → Add custom connector, URL `https://app.onmynod.com/mcp`.
  Press Connect, sign in to OnMyNod and choose a workspace.
- **ChatGPT**: in developer mode, add a custom MCP server with the same URL and OAuth sign-in.

You can see and disconnect these apps in OnMyNod under Settings → Connected apps.

## Other MCP clients

```json
{ "mcpServers": { "onmynod": { "url": "https://app.onmynod.com/mcp", "headers": { "Authorization": "Bearer YOUR_API_KEY" } } } }
```

Keep the API key out of shared files and chats. You can revoke it at any time in Settings → API keys.

## Command line

```bash
uv tool install onmynod   # or: pipx install onmynod
onmynod login
```

## Help

- Support: [support@onmynod.com](mailto:support@onmynod.com)
- [Privacy policy](https://onmynod.com/privacy) · [Terms](https://onmynod.com/terms)
