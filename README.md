# OnMyNod for AI assistants

[OnMyNod](https://onmynod.com) posts and schedules videos, photos and text posts on YouTube, TikTok, Instagram, Facebook, Threads, Bluesky and Mastodon, with
an approval step before anything goes live. This repository holds the OnMyNod plugin for Claude Code and Codex: the OnMyNod MCP
server plus a skill that teaches the assistant how to post safely (a dry run first, your confirmation, then the post).

You need an OnMyNod account. Assistants work with a member's permissions in one workspace: they can upload, post,
schedule and check posts, but they cannot approve posts, change settings or manage members. Posts made through an
assistant wait for an admin's approval unless that is turned off. Posts to YouTube always wait: you approve each one
yourself in the OnMyNod web app before anything reaches YouTube (YouTube's API policies require it), and the assistant
sees only your YouTube account's name, nothing read from YouTube.

MCP server address: `https://app.onmynod.com/mcp`

## What you can ask

- "Which accounts are connected to OnMyNod?"
- "Post my latest upload to YouTube and TikTok tomorrow at 9:00, title 'Ice ship'." (YouTube waits for your approval in the app)
- "Post these two photos to Bluesky and Instagram with the caption 'New colours'."
- "Which posts are still waiting for approval?"
- "Did yesterday's Instagram post go out? Retry it if it failed."
- "Move Friday's post to Saturday at 18:00."

Before posting, the assistant runs a dry run and shows you the accounts, texts, time and whether the post will wait
for approval; it posts only after you confirm.

## Tools

| Tool | What it does | Kind |
|---|---|---|
| `get_workspace` | Workspace name, time zone and whether posts wait for approval | read |
| `list_accounts` | Connected social accounts | read |
| `get_account_options` | Live posting options for one account (for example TikTok's allowed privacy levels) | read |
| `list_media` | Files already uploaded and ready to post (videos, photos, thumbnails, captions) | read |
| `create_upload` / `complete_upload` | Upload a file (the client sends the bytes with an HTTP PUT), then check it | write |
| `create_post` | Post or schedule a video, photos, text or a thread to one or more accounts; `dry_run` checks without posting | destructive |
| `list_posts` / `get_post` | Posts and the status and link of each delivery | read |
| `reschedule_post` | Move a post that has not started publishing | write |
| `cancel_delivery` | Cancel one delivery before or while it publishes | destructive |
| `retry_delivery` | Queue a failed or canceled delivery again | destructive |
| `edit_delivery` | Change a delivery's text or title before it is sent (YouTube: only until you approve it) | destructive |
| `mark_posted` | Record that a delivery to an account posted by hand was posted | write |
| `list_events` | Activity log of the workspace or of one post | read |

There are no tools to approve, reject or delete posts: those stay with the people in your workspace.

**Limitations.** claude.ai and ChatGPT cannot send a file's bytes themselves, so there you upload the video or photo in OnMyNod
(or with the command line below) and then ask the assistant to post it. Claude Code, Codex and the command line can
upload directly. Posting needs at least one connected account in OnMyNod.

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
