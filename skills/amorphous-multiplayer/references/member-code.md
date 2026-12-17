# Member code

Run code that members write with `amorphous.members.run(file, options)`. Each member file runs in its own worker: it cannot touch the page, the network or the abstract's data. Pass it what it may see in `state`, and accept its changes only through the `intents` you list; check every value. Draw with its `draw` hooks and `member.draw(ctx, layer, x, y)`. If a file hangs, runs too slowly or throws, it is paused and the rest of the abstract keeps going; show a paused state and offer `member.restart()`.

The `shared-world` starter is a full example: each lot is `plots/<lot-id>.js`.

## Start a member

```js
import { amorphous } from 'amorphous'

const member = await amorphous.members.run('parts/alice.js', {
  width: 448,
  height: 320,
  layers: ['draw'],
  props: { area: { id: 'alice', w: 14, h: 10 } },
  state: { players: [] },
  intents: {
    toast(text) { showToast(String(text).slice(0, 140)) },
    wall(data) { addWall(clampToArea(data)) },
  },
  onStatus({ status, reason, message }) { renderStatus(status, reason, message) },
})

function frame(now) {
  member.frame({ dt, now: amorphous.now(), scale: devicePixelRatio, state: latestState })
  member.draw(ctx, 'draw', areaX, areaY)
  requestAnimationFrame(frame)
}
```

## The member file

```js
export default function part(api) {
  api.send('toast', 'Hello')
  return {
    title: 'My part',
    update(dt) {},
    draw(ctx, now) { ctx.fillRect(0, 0, 20, 20) },
    interact(player) { api.send('toast', `Hi ${player.name}`) },
  }
}
```

Without an adapter, `api` has `props`, `state` (the latest snapshot), `surface` (`{ width, height }`), `now()` and `send(type, data)`. With `adapter: 'parts/api.js'`, a file of the abstract that runs in the same worker turns this core into the abstract's own API, such as `api.wall(x, y, w, h)`.

## The handle

| Call | What it does |
| --- | --- |
| `member.frame({ dt, now, scale, state })` | Sends one frame if the worker is free; otherwise skips it and returns `false`. Pass a new `state` object only when it changed. Safe to call every animation frame. |
| `member.draw(ctx, layer, x, y, w, h)` | Draws the latest picture of that layer, one frame behind. Clip it to the member's area yourself. |
| `member.call(name, ...args)` | Calls an event hook the file returned, such as `interact`, `enter` or `storeChanged`. Resolves with its JSON result. |
| `member.setState(state)`, `member.restart()`, `member.stop()` | Send state outside a frame, start a fresh worker, or end it. |
| `member.status`, `member.reason`, `member.message`, `member.info` | `starting`, `running`, `paused` or `stopped`; why it paused (`hung`, `slow`, `error`); the error; and the non-function fields the file returned, such as `title`. |

## Rules

1. Treat every intent as untrusted input. Clamp numbers, cut text, and keep changes inside the member's own area.
2. A member sees only `props` and `state`. Do not put private data or other people's records there unless everyone may see them.
3. Reads such as "who is here" come from `state` each frame, so they are one frame old. Writes are intents applied after the frame.
4. A file that does not answer within 750 ms, or is slow for about 45 frames, is paused. So is one that throws. Show that state and let its owner restart it.
5. Member files can import only other files of the abstract. Page web fonts are not loaded in the worker; use system fonts.
