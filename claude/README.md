# Claude

Claude the chat app connects through its own connector settings, not through the Claude Code command.

Add a remote MCP server:

- URL: `https://hubneura.com/mcp/server`
- Header: `Authorization: Bearer YOUR_TOKEN`

If the connector form has no header field, use the one-time URL HubNeura shows next to the token when you create the connection. That URL is the secret. Treat it like the token.

Claude Code in the terminal uses a different setup. See [`../claude-code/README.md`](../claude-code/README.md).
