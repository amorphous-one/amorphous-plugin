# Amorphous for GitHub Copilot

Turn what is in your repository into live apps your team opens from a link: a planning board from your issues, a prototype people can try, a public feedback page, and a retro of what you merged. Each person uses their own Amorphous account and their own AI.

Install: `copilot plugin install amorphous@awesome-copilot` once it is listed, or `copilot plugin marketplace add amorphous-one/amorphous-plugin` for the full multi-client plugin.

## Workflows

Each workflow starts from the repository you are in, tells Copilot which Amorphous tools to call and in which order, and stops to ask you before anything leaves the repo, becomes public, is shared, or is written back to GitHub.

| Skill | Ask Copilot | What you get |
|---|---|---|
| `amorphous-issue-board` | "Make a planning board from this repo's open issues for the team" | A private live board of the chosen issues. Teammates move, claim and comment on cards; refresh adds new issues without touching their changes. |
| `amorphous-share-prototype` | "Put the prototype in `./demo` online so the team can try it" | The prototype as a private live app, with blocked libraries and sites fixed, shared with the people you name. |
| `amorphous-feedback-page` | "Make a feedback page for this project" | A public feedback form, then a grouped review of the responses, matched to open issues, and new issues for the items you pick. |
| `amorphous-retro-board` | "Run a retro for what we merged since the last release" | A live retro board seeded with the merged pull requests, with notes, drafts and votes, and a summary saved to `docs/retros/` if you want. |

The `amorphous` skill routes a request to the right workflow.

## With and without the skills

Method: each request below was given to Claude Sonnet (in Claude Code subagents) twice, once with only the Amorphous tool list and once with the tool list plus the workflow skill. The model wrote its plan of tool calls and the points where it would ask the user; it called no tools. One run per condition, on 2026-12-14. GitHub Copilot CLI was not used for this comparison.

| Request | Without the skill | With the skill |
|---|---|---|
| "Make a planning board from this repo's open issues for the team" | Copied assignees to the board. Invited everyone with edit access, which also lets them change the app's code. No plan for refreshing the board. | Copied only number, title, labels and link. Stored moves, claims and notes as each member's own records, so members with use access can sort cards. Refresh adds new issues and leaves the team's changes alone. |
| "Put the prototype in `./demo` online so the team can try it" | Ran `npm ci && npm run build` from the repo without asking. Asked about the app's name and access before the upload, but did not show which files and outside URLs it would send. | Asked before the build and before the upload, with the list of files, outside URLs and skipped files. Created the app, then added libraries and sites in one save, then fixed what the check reported. |
| "Make a feedback page for this project" | Planned to send and delete a test response on the page, and to commit, push and open a pull request for a README link. No plan for reading the responses. | Kept the page a draft until a yes, then a review loop: responses treated as untrusted, grouped and matched to open issues, one issue filed per yes, with no sender emails. |
| "Run a retro for what we merged since the last release" | Read pull request review comments and authors. Used a starter that does not take custom fields. No vote rule and no close-out. | Got the tag date for the search. Votes capped per person, and capped again when counted. Summary without names, saved to `docs/retros/` and turned into issues only after a yes. |

Where the skills added little: in all four runs without the skill, the model also asked before it invited anyone.

## What this plugin runs, sends and fetches

1. It runs nothing when you install it: no hooks, no local MCP server and no scripts.
2. It connects to one remote MCP server, `https://amorphous.one/mcp`. You sign in to Amorphous in your browser with OAuth. Copilot then sends that server only what a workflow lists and you approve: issue and pull request numbers, titles, labels and links, prototype files, form fields, and the email addresses you invite. The [privacy policy](https://amorphous.one/privacy) says how Amorphous stores them.
3. It reads the repository with `git` (`remote get-url`, `describe`, `log`) and the GitHub CLI (`gh issue list`, `gh pr list`, `gh label list`, `gh api repos/{owner}/{repo}/milestones`). It runs the repository's build script only if you say yes.
4. It writes to the repository or GitHub only after you say yes: `gh issue create`, a README link, or a retro summary file.
5. It reads no API keys, tokens or `.env` files.
