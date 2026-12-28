# opencode config

Personal OpenCode configuration (config, agents, commands, skills), synced across machines via a private repo.

## Setup on a new machine

1. Install prerequisites:
   - Node.js + `npx` — MCP servers (chrome-devtools, playwright) and plugins
   - `uv` (`uvx`) — babelscribe MCP; downloads a ~1.6 GB model on first use
   - GitHub CLI (`gh`) — used by the commit agent
   - llama.cpp server running on port `9931` (local model provider)
2. Clone into the OpenCode config directory:
   - Linux/macOS: `~/.config/opencode`
   - Windows: `C:\Users\<user>\.config\opencode`

   ```sh
   git clone git@github.com:<user>/opencode-config.git ~/.config/opencode
   ```
3. Set environment variables (per machine):
   - `LLAMA_API_KEY` — API key for the local llama.cpp server
   - `LLAMA_HOST` — host of the llama.cpp server (`127.0.0.1` locally, or the
     PC's LAN IP when accessed from another machine)
   - `WEB_SEARCH_MCP` — absolute path to the web-search MCP entrypoint,
     e.g. `E:\mcps\web-search-mcp-v0.3.2\dist\index.js` (Windows) or
     `~/mcps/web-search-mcp/dist/index.js` (Linux)
4. `service.json` is generated locally by OpenCode (local server auth) — machine-specific, never committed.

## Layout

- `opencode.json` — global OpenCode config (providers, MCP, plugins)
- `cli.json` — TUI preferences
- `agents/` — subagent definitions
- `commands/` — slash commands (mirror the agents)
- `skills/` — skills