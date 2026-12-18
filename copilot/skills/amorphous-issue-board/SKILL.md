---
name: amorphous-issue-board
description: Turn this repository's open GitHub issues into a live, shared planning board on Amorphous that teammates open from a link and update with their own AI. Use when someone wants to triage, plan or split up the repo's issues with their team outside GitHub, for example for a planning meeting, a hack day or a non-technical stakeholder.
---

# Issue board from this repository

Build one Amorphous app that shows a snapshot of this repo's issues as cards the team can sort, claim and comment on. The issues stay in GitHub; the board is for planning around them.

## 1. Agree on the scope (ask once)

1. Find the repository from `git remote get-url origin`. If there is none, ask which repository.
2. Ask which issues to include: all open issues, one milestone, or one or more labels. Suggest the milestone that is due next (`gh api repos/{owner}/{repo}/milestones --jq '.[] | {title, due_on, open_issues}'`).
3. Ask what the team should decide on the board. Default columns: To sort, This week, Later, Not doing.
4. Say that the issue numbers, titles, labels and links will be copied to Amorphous, and go on only after a yes.

## 2. Read the issues (read-only)

Run `gh issue list --repo <owner/repo> --state open --limit 100 --json number,title,labels,milestone,url` with the filter the person chose. Do not copy issue bodies, comments or assignees to the board. Keep at most 100 issues; if there are more, say how many and ask for a narrower filter.

## 3. Build the board

1. Call `get_build_guide` once for the app's code.
2. Members with use access can change only records they added, so each team action is its own record that points at an issue:
   - `issues`: one record per issue with `number`, `title`, `labels` and `url`, written once by the owner.
   - `moves`: `{ issue, column }`. A card shows in the column of its newest move, or in the first column if it has none.
   - `claims`: `{ issue }`, shown with the claimer's name.
   - `notes`: `{ issue, text }`.
3. Call `create_app` with the files, a `contract` that declares the fields above for each collection, the `issues` as `records`, a shared `guide` that names the repo, the filter, the columns and the rule "issue numbers are unique; the board is a snapshot of GitHub", and `publish: true`.

## 4. Share it (only after a yes)

Ask who should get the board and whether they may move cards (use) or only look (view). Then call `invite_people`.

## 5. Refresh later

When the person asks to refresh, read the issues again, read the board's `issues` with `read_app_data` (`records.query`), and add only the issue numbers that are missing, with `change_app_data` in calls of up to 50 changes. Leave the team's moves, claims and notes alone. List issues that were closed since and ask before removing their cards.

## Do not

- Do not write anything back to GitHub (labels, comments, assignments, closes) unless the person asks for that separately.
