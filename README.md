# Amorphous

Make and reshape abstracts on [Amorphous](https://amorphous.one) with your own agent.

This plugin adds the Amorphous skill and connects the remote MCP server at `https://amorphous.one/mcp`. The first time your agent uses it, you sign in to Amorphous in your browser and approve the connection. You can disconnect it at any time in Amorphous Settings.

## Install

| Client | Install |
|---|---|
| Claude Code | `claude plugin marketplace add amorphous-one/amorphous-plugin && claude plugin install amorphous@amorphous` |
| Codex | `codex plugin marketplace add amorphous-one/amorphous-plugin && codex plugin add amorphous@amorphous` |
| GitHub Copilot CLI | `copilot plugin marketplace add amorphous-one/amorphous-plugin && copilot plugin install amorphous@amorphous` |
| VS Code | Open `vscode://chat-plugin/install?source=amorphous-one%2Famorphous-plugin&plugin=amorphous` |
| Gemini CLI | `gemini extensions install https://github.com/amorphous-one/amorphous-plugin` |
| Antigravity | `git clone https://github.com/amorphous-one/amorphous-plugin && agy plugin install ./amorphous-plugin` |
| Grok Build (Cursor) | `git clone https://github.com/amorphous-one/amorphous-plugin ~/.cursor/plugins/local/amorphous` |
| Any coding agent | `npx --yes amorphous-cli@latest setup` |

The CLI's `setup` command adds or updates the Amorphous skill in your Claude Code, Codex and Cursor folders. The skill asks you before it runs `setup`.

Chat apps: add `https://amorphous.one/mcp` as a custom connector.
