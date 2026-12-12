# Cursor

Cursor reads a remote MCP server from MCP settings, or from `.cursor/mcp.json` in a project. Copy [`mcp.json`](mcp.json) and replace `YOUR_TOKEN`.

Keep that file out of git if it contains a real token. A project `.gitignore` should include `.cursor/mcp.json` when the token is filled in. This example ships with the placeholder `YOUR_TOKEN` so it is safe to commit.

Ask Cursor to call `whoami` first. The result is the workspace, the person who created the connection, and the scopes that are on.
