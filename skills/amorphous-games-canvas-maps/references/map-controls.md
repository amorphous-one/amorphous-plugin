# Map and world controls

Use the controls that map and design tools use. People expect them.

| Input | Action |
| --- | --- |
| Wheel or two-finger trackpad scroll | Pan |
| Ctrl or ⌘ + wheel, or trackpad pinch | Zoom at the cursor |
| Drag on empty ground | Pan |
| Pinch on a touch screen | Zoom at the centre of the two fingers |
| Ctrl or ⌘ + `=` / `-` | Zoom in / out at the centre |
| A **Show all** button (and key F) | Fit the whole world on screen |

## How to build it

1. A trackpad pinch arrives as a `wheel` event with `ctrlKey` set to true. Treat `ctrlKey || metaKey` as zoom, and other wheel events as pan.
2. Listen with `addEventListener('wheel', onWheel, { passive: false })` and call `event.preventDefault()`, or the page scrolls or the browser zooms.
3. Zoom at the cursor: keep the world point under the cursor fixed. Convert the cursor to world coordinates before the zoom, change the zoom, then move the camera so that the same world point is under the cursor.
4. Clamp the zoom (for example 0.25 to 4) and clamp the camera so the world cannot leave the screen, with a margin.
5. While the person pans, stop camera follow. Start it again when they move their avatar or press a "back to me" control.
6. **Show all** is a good first view: it shows what exists before the person moves. Fit the world bounds with padding, and keep the result inside the zoom limits.
7. A tap or click without a drag can walk to that point. Tell a tap from a drag by distance (more than about 6 px is a drag).
8. On phones, keep controls large (at least 44 × 44 px) and away from the screen edges where the system takes gestures.

## Sources

- MDN, "Element: wheel event" (zoom gestures set `ctrlKey`; `passive: false` to cancel): https://developer.mozilla.org/en-US/docs/Web/API/Element/wheel_event
