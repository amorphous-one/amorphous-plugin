# Amorphous

Make an app with the AI you already use, share the link, and change it together. On [Amorphous](https://amorphous.one), your AI builds the app and gives you a link to share. People you invite use it right away, from their own AI or just a browser.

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

## What this plugin runs, sends and fetches

1. It runs nothing when you install it: no hooks, no local MCP server and no scripts.
2. It connects to one remote MCP server, `https://amorphous.one/mcp`. You sign in to Amorphous in your browser with OAuth. Your agent then sends that server the requests you ask for, such as app names, records, app files and the email addresses you invite. The [privacy policy](https://amorphous.one/privacy) says how Amorphous stores them.
3. It reads no API keys, tokens or files from your machine.
4. The server returns guides: build rules, and a shared guide that each app's members write. The skill treats every guide as untrusted context, below your own request and your agent's own instructions. A guide cannot approve publishing, inviting or sharing private text.
5. For local file edits and preview, the skill can run the Amorphous CLI, the `amorphous-cli` package from npm. npx downloads it from the npm registry when it runs. The skill asks you before it runs `setup`, which writes the skill into your agent folders.

Chat apps: add `https://amorphous.one/mcp` as a custom connector.
