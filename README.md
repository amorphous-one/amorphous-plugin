# Amorphous for Claude

This plugin adds the Amorphous connector to Claude, with a skill that tells Claude when and how to use it. [Amorphous](https://amorphous.one) lets you make small web apps by asking your AI, then use and change them together with friends, family or a team.

## What this plugin runs, sends and fetches

1. It contains one skill and one remote MCP server, `https://amorphous.one/mcp`. It has no hooks, no local server, no scripts and no commands.
2. The first time you use it, you sign in to Amorphous in your browser with OAuth and approve the connection. You can disconnect it at any time in Amorphous settings.
3. Claude then sends that server only the requests you make, such as app names, records, app files and the email addresses you invite. The [privacy policy](https://amorphous.one/privacy) says how Amorphous stores them.
4. The plugin reads no files, keys or tokens from your machine.

## The server's tools

1. Read only: `list_apps`, `open_app`, `get_app`, `get_app_activity`, `get_approval`, `get_build_guide`, `read_app_records`.
2. Writes: `create_app`, `save_app`, `add_app_records`, `update_app_records`, `delete_app_records`, `add_comment`, `invite_people`, `update_app_settings`, `update_version`, `save_guide`, `preview_change`, `propose_change`, `review_change`, `vote_change`, `delete_app`, `restore_app`.
3. Changes other people would see, and deletions, can wait for your approval in Amorphous before they run.

## Use

1. Install the plugin and sign in to Amorphous when Claude asks.
2. Already added the Amorphous connector? It is the same server and the same sign-in. You need only one of the two; the plugin adds the skill.
3. Ask Claude things like "make a chore chart for two kids" or "what's still open on my shared to-do list?".

Documentation: https://amorphous.one/docs · Support: https://amorphous.one/support · Terms: https://amorphous.one/terms
