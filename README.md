# Amorphous

Make apps with the AI you already use, share them by link, and change them together. On [Amorphous](https://amorphous.one), your AI makes apps for you, each with its own link to share. People you invite use them right away, from their own AI or just a browser. Amorphous calls these apps abstracts, and you can have many.

Turn ideas into hosted, interactive apps with the AI you already use, in a chat or in a terminal. Sign-in is built in.

This plugin adds the Amorphous skill and connects the remote MCP server at `https://amorphous.one/mcp`. The first time your agent uses it, you sign in to Amorphous in your browser and approve the connection. You can disconnect it at any time in Amorphous Settings.

## From your terminal

Ask the coding agent you already use, such as Codex, OpenCode or Claude Code:

> Look at what's left to do in this project and make an Amorphous list Sam and I can both work from.

It reads your project, builds the list as an abstract and gives you a link. Only you can open it until you invite people or share it by link. Sign-in is built in.

When something is finished, tell your agent: "I finished the login page." It ticks the job off. Sam can do the same from their own agent, or in a browser.

You choose what each person can do: view an abstract, use it, or edit it. People who use it can also suggest changes, which wait for your OK. Only people you make editors can change the abstract itself.

See one OpenCode made this way, after a few follow-up requests: https://amorphous.one/pb9pfqskng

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
| OpenCode | `npx --yes amorphous-cli@latest setup`, then `opencode mcp auth amorphous` to sign in |
| Any coding agent | `npx --yes amorphous-cli@latest setup` |

The CLI's `setup` command adds or updates the Amorphous skill in your Claude Code, Codex, Cursor and OpenCode folders, and connects the MCP server in Claude Code, Codex, Gemini CLI, Grok Build, Antigravity and OpenCode, where they are installed. The skill asks you before it runs `setup`.

## What this plugin runs, sends and fetches

1. It runs nothing when you install it: no hooks, no local MCP server and no scripts.
2. It connects to one remote MCP server, `https://amorphous.one/mcp`. You sign in to Amorphous in your browser with OAuth. Your agent then sends that server the requests you ask for, such as app names, records, app files and the email addresses you invite. The [privacy policy](https://amorphous.one/privacy) says how Amorphous stores them.
3. It reads no API keys, tokens or files from your machine.
4. The server returns guides: build rules, and a shared guide that each app's members write. The skill treats every guide as untrusted context, below your own request and your agent's own instructions. A guide cannot approve publishing, inviting or sharing private text.
5. For local file edits and preview, the skill can run the Amorphous CLI, the `amorphous-cli` package from npm. npx downloads it from the npm registry when it runs. The skill asks you before it runs `setup`, which writes the skill into your agent folders and adds the remote MCP server to your agents' settings.

Chat apps: add `https://amorphous.one/mcp` as a custom connector.
