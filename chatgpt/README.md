# ChatGPT

Add HubNeura only if your ChatGPT plan can attach a remote MCP server or a custom connector.

- URL: `https://hubneura.com/mcp/server`
- Header: `Authorization: Bearer YOUR_TOKEN`

ChatGPT on the web does not read a local `config.toml`. The Codex CLI on your machine does. If the web app cannot take a bearer token, use Codex or another client with the same HubNeura token. See [`../codex/README.md`](../codex/README.md).

The token is still one workspace. Sending and publishing stay behind the scopes you ticked and the confirm code.
