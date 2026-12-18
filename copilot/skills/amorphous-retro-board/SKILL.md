---
name: amorphous-retro-board
description: Run a team retrospective on Amorphous for the work merged in this repository over a period, with a live board where each teammate adds notes and votes from their own browser or AI, then save the agreed actions to the repo. Use when someone wants a sprint, release or project retro grounded in what actually shipped.
---

# Retro board from what shipped

Build a live retrospective board seeded with the pull requests merged in this repo, so the team talks about real work. At the end, summarise it and, after a yes, save the actions to the repo.

## 1. Agree on the period (ask once)

1. Ask for the period: since the last release tag, the last two weeks, or a date. For the last tag, get its date with `git log -1 --format=%cs "$(git describe --tags --abbrev=0)"`.
2. Ask for the format. Default: Went well, To improve, Actions, with 3 votes per person.
3. Say that the merged pull request numbers, titles and links will be copied to Amorphous, and go on only after a yes.

## 2. Read what shipped (read-only)

Run `gh pr list --state merged --search "merged:>=<YYYY-MM-DD>" --limit 100 --json number,title,url,labels,mergedAt`. Group the pull requests by area (from their labels or titles) in at most six groups.

## 3. Build the board

1. Call `get_build_guide` once for the app's code.
2. Collections:
   - `shipped`: one record per merged pull request (`number`, `title`, `url`, `group`), written once by the owner. Show them in the header, by group.
   - `notes`: `{ column, text }`, one per note. Each person writes and edits their own.
   - `votes`: `{ note }`, one per vote. Count them from the rows `watch` returns, and stop a person at the agreed number by their `created_by`.
   - Drafts: a person's unsent notes are private records until they add them to the board.
3. Call `create_app` with the files, a `contract` that declares the fields above for each collection, the `shipped` records (up to 100), a shared `guide` that names the period, the columns and the vote rule, and `publish: true`.

## 4. Invite the team (only after a yes)

Ask who should join, then call `invite_people` with `use` access so they can add notes and vote.

## 5. Close the retro

When the person says the retro is over:

1. Read `notes` and `votes` with `read_app_data` (`records.query`). Count at most the agreed number of votes per `created_by`, because the limit in the page does not stop an agent that writes records directly.
2. Show the top three notes in each column and the actions, with an owner where one was named. Leave out who wrote each note.
3. Ask before writing anything to the repo. After a yes, write `docs/retros/<YYYY-MM-DD>.md` with the summary and actions, and offer one GitHub issue per action with `gh issue create`, each after its own yes.
