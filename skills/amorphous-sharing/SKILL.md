---
name: amorphous-sharing
description: Share and manage an abstract with the amorphous-cli. Use when the person asks to invite people, notify members, make an abstract public or members-only, change what its link shows in chat apps, take public submissions, archive, delete or restore an abstract, or organise library folders.
compatibility: Needs Node.js to run amorphous-cli through npx.
---

# Share and manage an abstract

Do these only when the person asks. Run commands as `npx --yes amorphous-cli@latest <command>`; below, `amorphous-cli` is short for that.

## Invite and notify

- `amorphous-cli invite <email> use` or `edit` or `view`. It emails and prints the abstract's normal link. Add `--message "<text>"` to put a note in the email, only in words the person gave you. Signing in with that email, or opening the abstract from the CLI as that person, accepts it; `list` shows pending invites.
- `amorphous-cli join-link on` lets anyone who opens a members-only abstract's normal link join it after signing in, with use access, up to the member limit. `join-link off` stops new joins; people who joined stay. There is no separate join link. Turn it on only when the person asks, for example to share the link in a group chat.
- `amorphous-cli notify` emails members that the published version changed. It does not publish. Do that only when they ask.

## Who can open it

`amorphous-cli visibility anyone` lets anyone view the published abstract. Visibility alone does not allow public writes. A deliberately configured form can accept submissions from anyone who signs in; visitors who are not signed in are sent to sign in first. Test submission and the public read list on the live version. Public versions can expose record-query actions for selected collections; do not store sensitive records in guest-readable collections, and confirm form submissions are not queryable and members can review them. `amorphous-cli visibility members` keeps the abstract to invited people.

Link previews: a public abstract's link shows its name, description and picture in chat apps. A members-only abstract's link shows its name and description by default. When you make an abstract members-only or first invite people, tell the person once that its name shows in link previews, and offer `amorphous-cli link-preview off`. Chat apps may keep an old preview for a while.

Honor public submission requests when they fit the abstract. Use a dedicated form action with only the requested fields, appropriate validation, and a clear review path; do not expose the shared collection or accept arbitrary records from the public. Use member access when people need to browse and update shared records together.

Member tiers, scores, and roles inside an abstract are records on that abstract.

## Let members change some files

The owner can let a member with use access change some files: `amorphous-cli grant <person> --paths "plots/lot-03.js,plots/lot-03/**"`. That member's pushes and changes inside those paths need no review. `abstract.json` cannot be granted.

To grant files to whoever claims something, add `"grants"` to `abstract.json`: `[{ "collection": "claims", "where": { "status": "claimed" }, "paths": ["plots/{lot}.js", "plots/{lot}/**"] }]`. The person who created a matching shared record can change those paths. `{lot}` comes from the record and must be letters, digits, `-` or `_`. Keep shared code outside the granted folder, so no claim can name it.

## Archive, delete and restore

- `amorphous-cli archive` removes an abstract from the active library but does not change its live version's visibility. If its public link should stop working, run `amorphous-cli visibility members` before archiving and verify that an anonymous visit asks the person to sign in. `amorphous-cli restore` returns it to the active library but does not change visibility; set it to `anyone` explicitly if the public link should be available again.
- `amorphous-cli delete [app] --yes` (owner) deletes it for everyone; `deleted` lists what you can restore and `undelete` restores it within 7 days. Run these only when asked.

## Library folders

Use `amorphous-cli folder list` to inspect library folders, `amorphous-cli folder new --name "<name>"` to create one, and `amorphous-cli folder move <folder> --parent <id|none>` to reorganize them. Remove an empty folder with `amorphous-cli folder remove <folder>`; move its abstracts and subfolders out first.
