---
name: amorphous-sharing
description: Share and manage an abstract with the amorphous-cli. Use when the person asks to invite people, notify members, make an abstract public or members-only, change what its link shows in chat apps, take public submissions, archive, delete or restore an abstract, organise library folders, or install an abstract on a phone or computer, get its notifications or change its icon.
compatibility: Needs Node.js to run amorphous-cli through npx.
---

# Share and manage an abstract

Do these only when the person asks. Run commands as `npx --yes amorphous-cli@latest <command>`; below, `amorphous-cli` is short for that.

## Invite and notify

- `amorphous-cli invite <email> use` or `edit` or `view`. It emails and prints the abstract's normal link. Add `--message "<text>"` to put a note in the email, only in words the person gave you. Signing in with that email, or opening the abstract from the CLI as that person, accepts it; `list` shows pending invites.
- The owner can give one member a custom set of abilities (**Custom** in the person's role menu in Sharing), for example someone who can use the abstract and also invite people or change members. That member invites and manages people only with roles whose abilities they hold, never themselves or the owner. `invite` works for them as for the owner.
- `amorphous-cli join-link on` lets anyone who opens a members-only abstract's normal link join it after signing in, with use access, up to the member limit. `join-link off` stops new joins; people who joined stay. There is no separate join link. Turn it on only when the person asks, for example to share the link in a group chat. `join-link on --names on` lets people join with only a name, and `--names off` ends that. Nobody checks the name, so say first that anyone who gets the link can join as anyone, and do not use it for anything private.
- `amorphous-cli notify` emails members that the published version changed, and sends a notification to members who turned notifications on in the App tab. It does not publish. Do that only when they ask.

## Who can open it

`amorphous-cli visibility anyone` lets anyone view the published abstract. Visibility alone does not allow public writes. A deliberately configured form can accept submissions from anyone who signs in; visitors who are not signed in are sent to sign in first. Test submission and the public read list on the live version. Public versions can expose record-query actions for selected collections; do not store sensitive records in guest-readable collections, and confirm form submissions are not queryable and members can review them. `amorphous-cli visibility members` keeps the abstract to invited people.

Link previews: a public abstract's link shows its name, description and picture in chat apps. A members-only abstract's link shows its name and description by default. When you make an abstract members-only or first invite people, tell the person once that its name shows in link previews, and offer `amorphous-cli link-preview off`. Chat apps may keep an old preview for a while.

Search engines are asked to leave every abstract out. When the owner wants a public abstract to be found in search, run `amorphous-cli link-preview --search on`. It lists the name and description, so write a clear description first (`link-preview --description`).

Honor public submission requests when they fit the abstract. Use a dedicated form action with only the requested fields, appropriate validation, and a clear review path; do not expose the shared collection or accept arbitrary records from the public. Use member access when people need to browse and update shared records together.

Member tiers, scores, and roles inside an abstract are records on that abstract.

## What Amorphous does not take

- Against the law: Nothing illegal, and nothing that helps people break the law.
- Children: Never sexual content that involves anyone under 18.
- Explicit or graphic: No explicit sexual content and no graphic violence.
- Hate and harm: No harassment, hate or threats, and nothing that encourages people to hurt themselves.
- Other people’s private details: Do not publish someone’s private details without their OK.
- Scams and malware: No scams, phishing, malware or fake offers.
- Asking for secrets: Do not ask people for passwords, card numbers, wallet phrases or ID numbers.
- Pretending to be someone: Do not pretend to be another person or company, and do not copy a real sign-in page.
- Spam: No bulk messages or pages made only to trick search engines.
- Other people’s work: Use only content you have the right to use.
- Live keys: Do not put working passwords or secret keys in an app.

If a request breaks one, say which and offer a version that fits. Ordinary personal, family, school and work abstracts are fine. The rules with examples: https://amorphous.one/rules

### When something is refused or held

Errors with `--json` have a code. Tell the person the message in your own words.

- `content_refused`: the version has something that cannot be public, such as a password or card field. The message names the file. Take it out, or keep the abstract members-only.
- `content_held`: a check or a person looks at it first. It goes public by itself afterwards. Do not publish it again.
- `company_rule`: a rule of the person's company. The same command gives the same answer.
- `company_approval`: an admin of the company was asked. It goes on by itself after a yes.
- `company_sign_in`: the person signs in with their company. Run `login`.

In a company, `list` shows which abstracts belong to it. Only its admins change its rules, in the browser.

## Let members change some files

The owner can let a member with use access change some files: `amorphous-cli grant <person> --paths "plots/lot-03.js,plots/lot-03/**"`. That member's pushes and changes inside those paths need no review. `abstract.json` cannot be granted.

To grant files to whoever claims something, add `"grants"` to `abstract.json`: `[{ "collection": "claims", "where": { "status": "claimed" }, "paths": ["plots/{lot}.js", "plots/{lot}/**"] }]`. The person who created a matching shared record can change those paths. `{lot}` comes from the record and must be letters, digits, `-` or `_`. Keep shared code outside the granted folder, so no claim can name it.

## Archive, delete and restore

- `amorphous-cli archive` removes an abstract from the active library but does not change its live version's visibility. If its public link should stop working, run `amorphous-cli visibility members` before archiving and verify that an anonymous visit asks the person to sign in. `amorphous-cli restore` returns it to the active library but does not change visibility; set it to `anyone` explicitly if the public link should be available again.
- `amorphous-cli delete [app] --yes` (owner) deletes it for everyone; `deleted` lists what you can restore and `undelete` restores it within 7 days. Run these only when asked.

## Library folders

Use `amorphous-cli folder list` to inspect library folders, `amorphous-cli folder new --name "<name>"` to create one, and `amorphous-cli folder move <folder> --parent <id|none>` to reorganize them. Remove an empty folder with `amorphous-cli folder remove <folder>`; move its abstracts and subfolders out first.

## On phones and computers

People can install an abstract like an app, with its own name and icon, from the **App** tab of its Amorphous panel on the live page. The same tab turns on notifications for mentions, new versions and access changes. When someone asks how to get the abstract on their phone or computer, or how to get notified, point them there. On an iPhone they install it first, then turn notifications on.

An abstract can remind people at a time they choose. In `app.js`: `await amorphous.reminders.set({ key: 'practice', text: 'Practice at 18:00', at: '2027-03-01T17:00', repeat: 'weekly' })`.

- `key` names the reminder: setting it again changes it. `at` is a local time or a `Date`; it keeps its local hour when the clocks change. `repeat` is `'daily'`, `'weekly'` or left out.
- `for: 'everyone'` reaches every member and shows who set it. Only the owner and editors can set one, and only from a button that says so. Everyone else sets reminders for themselves.
- `amorphous.reminders.list()` gives `{ reminders, notificationsOn }`. When `notificationsOn` is false, say that they turn on notifications in the **App** tab of the Amorphous panel, else nothing arrives.
- `amorphous.reminders.remove(key)` ends one. Reminders do not work for visitors who are not members, or in the preview.
- For a list that starts fresh each week, do not delete last week's records. Save the week's first day in a field (`week: '2027-03-01'`) and show the records of the current week, so earlier weeks stay readable.

- Icon: `icon <image.png>` sets it from a PNG, JPEG or WebP (owner). A square image at least 512 pixels wide works best. Without one, the abstract shows its leading emoji or first letter on a colour.
- Colours: `"install": { "theme_color": "#1f6feb", "background_color": "#ffffff" }` in `abstract.json` sets the installed window's title bar and launch screen. Match them to the design.
