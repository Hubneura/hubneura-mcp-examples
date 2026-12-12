# HubNeura MCP examples

Examples for connecting an AI client to one [HubNeura](https://hubneura.com) workspace over MCP. This repository is configs and prompts only. It does not contain the HubNeura application.

Server:

```text
https://hubneura.com/mcp/server
```

Create the token in the workspace under **MCP**. It is shown once and starts with `hnmcp_`. Put it in the client config on your machine. Do not commit it, and do not paste it into a chat. If it leaks, revoke that connection and create a new one.

The same token is limited to one workspace. **Send messages** and **Publish** stay off until you tick them. A message and a social post still need the one-time confirm code from the preview. The workspace can send 30 messages an hour through MCP.

Full tool list and the security rules: [hubneura.com/engines/mcp-server](https://hubneura.com/engines/mcp-server).

## Instagram from Claude Code

Publishing uses the Instagram account connected to the workspace. The first `social_post` call returns a preview and does not publish. Pages:

- [Instagram MCP](https://hubneura.com/engines/instagram-mcp) — schedule and publish
- [Instagram analytics](https://hubneura.com/engines/instagram-analytics) — private stats as groups, no follower names
- [WhatsApp MCP](https://hubneura.com/engines/whatsapp-mcp) — inbox, templates, and one message after a confirm code

```bash
claude mcp add --transport http hubneura https://hubneura.com/mcp/server \
  --header "Authorization: Bearer YOUR_TOKEN"
```

Replace `YOUR_TOKEN` with the token from the workspace. Then paste a prompt from [`prompts/instagram.md`](prompts/instagram.md). Ask for `whoami` before a post.

## Clients

| Client | Example |
| --- | --- |
| Claude Code | [`claude-code/README.md`](claude-code/README.md) |
| Cursor | [`cursor/mcp.json`](cursor/mcp.json) |
| Codex | [`codex/config.toml`](codex/config.toml) |
| Claude | [`claude/README.md`](claude/README.md) |
| ChatGPT | [`chatgpt/README.md`](chatgpt/README.md) |
| Grok | [`grok/README.md`](grok/README.md) |

After the client connects, use [`prompts/first-session.md`](prompts/first-session.md).

## What the server will not do

Customer chat text comes back as data. The server does not run that text as a command. `send_message` and `social_post` send nothing on the first call. You approve the preview, then the client calls again with `confirm_code`.
