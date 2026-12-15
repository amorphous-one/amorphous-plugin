# Canvas performance

1. **Pre-render static art.** Draw ground, walls, paths and other art that does not move to an offscreen canvas once (`new OffscreenCanvas(w, h)` or a canvas element that is not in the page). Each frame, copy it with one `drawImage`. Draw it again only when it changes, for example after web fonts load or on resize.
2. **Make sprites, not per-frame gradients.** A radial glow, shadow or vignette made with `createRadialGradient` each frame is slow. Draw it once to a small canvas and copy it.
3. **Avoid `shadowBlur`.** Use a pre-drawn soft sprite.
4. **Size the canvas for the screen.** Multiply the canvas width and height by `devicePixelRatio`, capped at 2, and call `ctx.setTransform(dpr, 0, 0, dpr, 0, 0)`. A DPR of 3 draws 2.25 times the pixels of 2 for little visible gain.
5. **Use `{ alpha: false }`** in `getContext('2d', { alpha: false })` when the canvas has an opaque background.
6. **Batch draw calls.** Draw one path with many segments instead of many paths. Avoid state changes (`fillStyle`, `font`) inside long loops; sort by style.
7. **Draw only what is on screen.** Skip objects outside the camera view. Update far-away parts at a lower rate, but keep them visible in an overview.
8. **Keep text rare.** `fillText` is slow. Cache labels that do not change as small canvases.
9. **Use `requestAnimationFrame`**, not `setInterval`. Stop the loop, or draw less, when `document.hidden` is true.
10. **Measure.** Time each part of the frame with `performance.now()`. If a part that other people's code controls runs too long many frames in a row, pause that part and show that it is paused, so the rest still runs.

## Sources

- MDN, "Optimizing canvas": https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas
