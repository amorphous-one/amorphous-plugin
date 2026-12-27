---
name: amorphous-bring-it-here
description: Turn something the person already made into an abstract that other people can use and change with them. Use when they paste or upload the code of a Claude artifact, a ChatGPT site or canvas, a page from another app builder, an HTML or React file, or a spreadsheet, and want to share it, keep its data, or let others add to it.
---

# Bring an app here

The person wants the app they know, working for more than one person. Keep how it looks and what it does. Change where it saves, and who may change what.

## 1. Get everything

Ask for what is missing in one message, in everyday words:

- **The code.** Claude artifact: open it, show its code, copy all of it. ChatGPT canvas or site: ask ChatGPT for the complete source in one block, or download it. Another builder: its export. A link alone is not enough when the page needs a sign-in.
- **The data, if there is any to keep.** Entries live apart from the code. Ask them to export it, or to ask the AI that made it: “Give me everything saved in this app as JSON.” A spreadsheet: a CSV file.
- **Who will use it with them**, if they have not said. It decides step 3.

Never ask for passwords, keys or session cookies. If the code holds an API key, leave it out and say so.

## 2. Find what will not work here

| In the code | What to do |
| --- | --- |
| `window.storage`, `localStorage`, `sessionStorage`, or lists kept only in memory | Move what people share to records (step 3). Keep only this-device settings, such as a colour theme, in `localStorage`. |
| React with JSX | The browser gets your files as they are, so JSX does not run. Rewrite it as plain HTML, CSS and an ES module. For a large app, keep React with `react`, `react-dom/client` and `htm` from `add_libraries` (CLI: `add`). |
| Tailwind classes | Write the CSS they stand for in `styles.css`. |
| `window.claude`, `sendPrompt`, or calls to an AI service | There is no AI inside an abstract. People ask their own AI, which reads and changes the records. Take the button out, and say so. |
| Calls to the app's own server (`/api/…`) or a database | Records replace them. |
| Another website | Declare it (`add_sites`), and only if it still needs it. |
| Sign-in, user lists, invitations | Take them out. Amorphous signs people in; use `amorphous.me()` and `amorphous.names()`. |
| Payments, emails, jobs that run at night | Not here. Reminders at a set time work: see `amorphous-sharing`. |

Tell the person about anything they will miss before you build, not after. Then go on without waiting, unless what goes is the point of the app.

## 3. Decide what is shared

Go through every kind of thing the app saves and put it in one of three places:

1. **Shared, each person changes their own:** records in a collection. This is the default.
2. **Shared, everyone changes everything:** the same, with `membersCanEdit`, `membersCanDelete` and `mergeWrites` in the contract, saved with `amorphous.data.update`.
3. **Only for the person who wrote it:** `visibility: 'private'`.

One record for each thing (a task, a cost, an answer), never one record that holds the whole list: two people who save a list at the same time lose each other's changes. Artifacts often keep everything under one key, so split it.

`membersCanEdit` takes `true` or a list of fields (`["last"]`), and stands beside `bodySchema` in `contract.json`. No ability in `me().abilities` shows it, so show those buttons to everyone who may use the abstract.

Show the list with `amorphous.data.watch`, so what others add appears without a refresh. Declare each collection's fields.

## 4. Move the data

Turn each old entry into one record that fits the new fields, and give them with the new abstract (`records` in `create_app`). With the CLI, write shared ones in `data.ndjson` and private ones in `private.ndjson`, one per line with its `collection`. Private ones become the entries of the person who pushes. Then run `push --publish-live`, and after it `push --data`; it adds only the records the abstract does not have, so it is safe to run again. Keep dates and amounts exactly. A count that people add to, such as “sold 4”, stays a number in its record when only one person changes it. Otherwise keep the old number as the start and add one record for each new one. Do not put them in `app.js`: two open copies would add them twice. Read the records back and count: say how many entries there were and how many arrived.

## 5. Check it with two people

1. Open it as the owner and as a second person (`serve` and `?as=ana`). Add something as each. Both see both without a refresh. `serve` saves what you add in `data.ndjson` and `private.ndjson`: keep a copy of both first, and put them back before `push --data`. Private entries from `private.ndjson` show without `?as`, not as a named person.
2. Reload. Everything is still there.
3. Compare it with the original, screen by screen and on a phone. If you cannot run the original, ask for a picture of it, or go through its code part by part. Put back what you lost.

Then give the link, say in one line what is better now and what is gone, and offer to invite the people it is for. The original keeps running where it was until they stop using it. Say that new entries there do not come over.
