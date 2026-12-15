# Springs and physics

## The problem

A spring written as `v += (-k * x - c * v) * dt; x += v * dt` is stable at 60 fps and can explode at 20 fps. For a stiff spring (angular frequency 20, damping ratio 0.76), one step at `dt = 0.05` multiplies the error by about −1.03: the value overshoots more each frame and shakes forever. Capping `dt` alone does not fix it.

## Use one of these

### 1. A closed-form damped spring (preferred for easing a value to a target)

Exact for any `dt`, so it never explodes. `halflife` is the time in seconds to close half the distance.

```js
function springTo(state, target, halflife, dt) {
  const y = (4 * Math.LN2) / Math.max(halflife, 1e-5) / 2
  const j0 = state.x - target
  const j1 = state.v + j0 * y
  const e = Math.exp(-y * dt)
  state.x = e * (j0 + j1 * dt) + target
  state.v = e * (state.v - j1 * y * dt)
}
```

Use it for camera follow, squash and stretch, zoom, UI that slides into place.

### 2. Fixed sub-steps (for game physics: momentum, friction, collisions)

Run the simulation in steps of a fixed size, and carry the remainder to the next frame.

```js
const STEP = 1 / 120
let carry = 0
function frame(dt) {
  carry += Math.min(dt, 0.25)
  while (carry >= STEP) {
    simulate(STEP)
    carry -= STEP
  }
  draw(carry / STEP)
}
```

`Math.min(dt, 0.25)` stops a long pause (a background tab) from running thousands of steps. `draw` can blend the last two states with `carry / STEP` for smooth motion.

## Guards

1. If a value becomes `NaN` or very large, reset it to the target and set its velocity to 0.
2. Make the simulation the same for everyone only where it must be: base shared timing on `amorphous.now()` (server time), not on each browser's frame count.

## Sources

- Daniel Holden, "Spring-It-On: The Game Developer's Spring-Roll-Call": https://theorangeduck.com/page/spring-roll-call
- Glenn Fiedler, "Fix Your Timestep!": https://gafferongames.com/post/fix_your_timestep/
