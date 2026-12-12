# Codex

Codex CLI, the Codex IDE extension, and the ChatGPT desktop app on the same machine share `~/.codex/config.toml`. ChatGPT on the web does not read that file.

Put the token in the environment, not in the toml file:

```bash
export HUBNEURA_MCP_TOKEN="YOUR_TOKEN"
```

Then either paste [`config.toml`](config.toml) into `~/.codex/config.toml`, or add the server from the shell:

```bash
codex mcp add hubneura \
  --url https://hubneura.com/mcp/server \
  --bearer-token-env-var HUBNEURA_MCP_TOKEN
```

`bearer_token_env_var` is the variable name. Codex sends it as `Authorization: Bearer`. Check with `codex mcp list`, then ask Codex to call `whoami`.
