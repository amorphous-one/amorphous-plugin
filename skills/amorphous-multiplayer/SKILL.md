---
name: amorphous-multiplayer
description: Real-time multiplayer for abstracts. Use when an abstract shows other people live (positions, cursors, "typing…", who is here), sends one-off moments such as emotes or pings, lets several people edit the same things at once (a whiteboard, a shared canvas, a board of notes), or runs code that members wrote, such as a shared world where each member builds a part.
---

# Multiplayer in an abstract

Choose the right channel for each kind of state. Then read the reference for it.

| State | Use | Read |
| --- | --- | --- |
| Positions, cursors, "typing…", who is looking at what | `amorphous.presence` | [references/presence-broadcast.md](references/presence-broadcast.md) |
| One-off moments: emotes, pings, sounds | `amorphous.broadcast` | [references/presence-broadcast.md](references/presence-broadcast.md) |
| Anything that must still be there after a reload: claims, chat history, scores, saved places | records (`amorphous.data`) | the Bridge section of the Amorphous skill or build guide |
| Things everyone moves and edits together: notes, shapes, cards on a board | records with `update`, `batch` and `files` | [references/shared-boards.md](references/shared-boards.md) |
| Code that members write for their own part of the abstract | member code | [references/member-code.md](references/member-code.md) |

## Rules

1. Presence is live, fast and forgotten when the tab closes. People who are not on the page miss a broadcast.
2. Presence and broadcast run only in the browser. Agents cannot read or send them through MCP or the CLI; to show something to everyone later, write a record.
3. Never trust presence or broadcast for who owns or did something. Use a record and its `created_by`.
4. In a render loop, draw other people with `amorphous.presence.sample(key)`, so movement stays smooth between updates.
5. For counters and votes, insert one record per vote or increment and count them. A record change (`replace`) merges into the stored record and needs its current revision; when two people change it at once, one gets a 409 conflict and must re-read and retry. Turns that one record holds need that retry.
6. Do not save a position as a record on every move. Use presence for the live position, and save a record only when a person stops in a place they want to keep (for example every few seconds at most, or on leave).
7. Test with two or more people. With the CLI, `amorphous-cli serve --players 3` prints one link per person; open each in its own tab or browser context. Add `?as=<name>` to any serve link to act as someone else, and `&role=editor`, `&role=use` or `&role=guest` to change their access.
