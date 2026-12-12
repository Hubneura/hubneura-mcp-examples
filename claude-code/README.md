# Claude Code

Official command shape from the [Claude Code MCP docs](https://code.claude.com/docs/en/mcp). Replace `YOUR_TOKEN` with the token HubNeura showed once. The command stores the header on this machine. It does not belong in git.

```bash
claude mcp add --transport http hubneura https://hubneura.com/mcp/server \
  --header "Authorization: Bearer YOUR_TOKEN"
```

Then in Claude Code run `/mcp` and check that `hubneura` connected. Ask it to call `whoami` before anything else. The workspace name should match the account you connected.

`--header` goes after the URL. The header is one quoted argument: `Authorization: Bearer YOUR_TOKEN`.
