# Presence and broadcast

Both are ephemeral: nothing is stored, nothing is replayed, and nothing counts against record write limits. Only signed-in members of the abstract take part. For a guest, or a signed-in person who is not a member of a public abstract, `set` and `send` do nothing and `others()` is empty.

## Presence: live state of each open tab

```js
import { amorphous } from 'amorphous'

amorphous.presence.set({ x: 4, y: 7, look: 'red' })

const stop = amorphous.presence.watch((others, change) => {
  // change.type: 'initial' | 'enter' | 'update' | 'leave' | 'reset'
  renderPeopleList(others)
})

function frame() {
  for (const other of amorphous.presence.others()) {
    const state = amorphous.presence.sample(other.key)
    if (state) drawAvatar(state.x, state.y, other.name)
  }
  requestAnimationFrame(frame)
}
requestAnimationFrame(frame)
```

| Call | What it does |
| --- | --- |
| `presence.set(partial)` | Merge `partial` into my state. A key set to `undefined` is removed. JSON object, at most 1024 bytes. Sent at most 10 times a second (the latest wins) and sent again every 15 s. |
| `presence.clear()` | Remove me from everyone's list now. Closing the tab does the same. |
| `presence.get()` | My state, or `null`. |
| `presence.others()` | `[{ key, id, name, state, at }]`, one per other open tab, my own other tabs included. `key` is the tab, `id` is the person, `name` comes from Amorphous (not from the state). An entry goes after 30 s without a message. |
| `presence.watch(fn)` | Calls `fn(others, change)` at once (`change.type` is `initial`) and on each change. `reset` means the connection dropped and the list was emptied. Returns a stop function. |
| `presence.sample(keyOrPersonId, { at, delay })` | That tab's state with every top-level number interpolated at `now - delay` (default 150 ms). Use it in `requestAnimationFrame`. |

## Broadcast: one-off events

```js
amorphous.broadcast.send('emote', { emoji: '👋' })
const off = amorphous.broadcast.on('emote', (payload, from) => showEmote(from.key, payload.emoji))
```

1. `send(event, payload)` returns `true` when sent, and `false` when not connected, not allowed, or over the rate (20 a second, burst 20). `event` is 1–64 characters of letters, digits and `_ . : -`. `payload` is JSON, at most 4096 bytes.
2. The sender does not receive its own event: show it locally too.
3. `on(event, fn)` calls `fn(payload, from)` with `from = { key, id, name, at }`. It returns a stop function.

## Trust

`from.id`, `key` and presence state come from the sending browser. Another member could fake them. They are fine for positions, cursors and emotes. For ownership, scores and votes, use records and `created_by`.

## Patterns

1. **Smooth movement:** send position with `presence.set` on change (it coalesces), draw with `sample`.
2. **Chat:** a message that people should read later is a record (with `expires_at` if it should go away); show it as a bubble as well.
3. **Emotes and pings:** `broadcast.send`, and draw it locally for the sender.
4. **Who is here:** `presence.watch` for the list, `amorphous.names()` is not needed because `name` is already filled in.
5. **Warm start:** keep the last records in `localStorage` and draw them before the first `watch` call. Presence fills in within about a second.
