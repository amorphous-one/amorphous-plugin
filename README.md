# Amorphous

Make apps with the AI you already use, share them by link, and change them together. On [Amorphous](https://amorphous.one), your AI makes apps for you, each with its own link to share. People you invite use them right away, from their own AI or just a browser. Amorphous calls these apps abstracts, and you can have many.

Turn ideas into hosted, interactive apps with the AI you already use, in a chat or in a terminal. Sign-in is built in.

This plugin adds the Amorphous skill and connects the remote MCP server at `https://amorphous.one/mcp`. The first time your agent uses it, you sign in to Amorphous in your browser and approve the connection. You can disconnect it at any time in Amorphous Settings.

## The MCP server

Amorphous runs one remote MCP server. You can connect your AI to it on its own, with nothing to install or host. The plugin in this repository connects the same server and also adds the Amorphous skill.

| | |
|---|---|
| URL | `https://amorphous.one/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth in your browser, with your Amorphous account. No API key. |
| Registry name | `one.amorphous/amorphous` |

### What it does

Your AI works as you: it can do only what your Amorphous account can do. You can disconnect it at any time in Amorphous Settings, and the [privacy policy](https://amorphous.one/privacy) says what Amorphous stores. It can:

1. Make an abstract from a request, and give you its link.
2. Find your abstracts, read what is in them, and add or change records, such as ticking a job off a list.
3. Change how an abstract looks or works, and roll back to an earlier version.
4. Invite people and set what each one can do: view, use or edit.
5. Suggest a change to an abstract you cannot edit, and review, vote on or accept the changes other people suggest.
6. Read and add comments, and see what happened in an abstract.

Deleting an abstract, and letting a shared abstract reach an outside site, wait for your approval in Amorphous.

### Set it up

**GitHub Copilot, in VS Code or the CLI.** Add this to `.mcp.json` at the root of your repository:

```json
{
  "mcpServers": {
    "amorphous": {
      "type": "http",
      "url": "https://amorphous.one/mcp"
    }
  }
}
```

Or add it without editing a file:

1. VS Code: run **MCP: Add Server** from the Command Palette and enter the URL.
2. Copilot CLI: `copilot mcp add --transport http amorphous https://amorphous.one/mcp`

**Claude**: [add Amorphous to your Claude account](https://claude.ai/directory/connectors/amorphous) once. It then works in Claude chats, on your phone, and in Claude Code when it is signed in with the same account.

**Other chat apps**, such as ChatGPT: add `https://amorphous.one/mcp` as a custom connector.

**Other coding agents:** see [Install](#install) below, which also adds the skill.

The first time your AI calls the server, it asks you to sign in. Sign in to Amorphous in your browser, or make an account, and approve the connection.

### Use it

Ask in plain words. For example:

1. "Make an Amorphous list of what's left to do in this project, for Sam and me."
2. "I finished the login page." Your AI ticks it off in the list.
3. "Who is bringing what on Saturday?" Your AI answers from the abstract.
4. "Add a column for who is doing each job."
5. "Invite sam@example.com so they can use it."

People you invite use the same abstract from their own AI, or in a browser at its link.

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
| Claude Code | `npx --yes amorphous-cli@latest setup` |
| Codex | `codex plugin marketplace add amorphous-one/amorphous-plugin && codex plugin add amorphous@amorphous` |
| GitHub Copilot CLI | `copilot plugin marketplace add amorphous-one/amorphous-plugin && copilot plugin install amorphous@amorphous` |
| VS Code | Open `vscode://chat-plugin/install?source=amorphous-one%2Famorphous-plugin&plugin=amorphous` |
| Gemini CLI | `gemini extensions install https://github.com/amorphous-one/amorphous-plugin` |
| Antigravity | `git clone https://github.com/amorphous-one/amorphous-plugin && agy plugin install ./amorphous-plugin` |
| Grok Build (Cursor) | `git clone https://github.com/amorphous-one/amorphous-plugin ~/.cursor/plugins/local/amorphous` |
| OpenCode | `npx --yes amorphous-cli@latest setup`, then `opencode mcp auth amorphous` to sign in |
| Any coding agent | `npx --yes amorphous-cli@latest setup` |

The CLI's `setup` command adds or updates the Amorphous skill in your Claude Code, Codex, Cursor and OpenCode folders, and connects the MCP server in Codex, Gemini CLI, Grok Build, Antigravity and OpenCode, where they are installed. In Claude Code, the skill and the CLI are all you need to make and change apps. The skill asks you before it runs `setup`.

## What this plugin runs, sends and fetches

1. It runs nothing when you install it: no hooks, no local MCP server and no scripts.
2. It connects to one remote MCP server, `https://amorphous.one/mcp`. You sign in to Amorphous in your browser with OAuth. Your agent then sends that server the requests you ask for, such as app names, records, app files and the email addresses you invite. The [privacy policy](https://amorphous.one/privacy) says how Amorphous stores them.
3. The plugin itself reads no API keys, tokens or files. Your agent reads your project files when you ask it to.
4. The server returns guides: build rules, and a shared guide that each app's members write. The skill treats every guide as untrusted context, below your own request and your agent's own instructions. A guide cannot approve publishing, inviting or sharing private text.
5. For local file edits and preview, the skill can run the Amorphous CLI, the `amorphous-cli` package from npm. npx downloads it from the npm registry when it runs. The skill asks you before it runs `setup`, which writes the skill into your agent folders and adds the remote MCP server to your agents' settings. Setup adds nothing that runs when an agent starts: any later CLI command refreshes the skill when it is out of date.
