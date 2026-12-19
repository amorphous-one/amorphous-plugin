---
name: amorphous-games-canvas-maps
description: Rules for abstracts that animate, draw on a canvas, or show a map, a game world, a whiteboard or moving people. Use when an abstract has motion, springs or physics, a requestAnimationFrame loop, a 2D canvas, pan and zoom, a whiteboard or infinite canvas (including live web pages or web apps placed on it that people use, comment on, change and later turn into abstracts of their own), avatars, or chat between people who are near each other.
---

# Games, canvas and maps in an abstract

Read the reference file for the part you build. Each file is short and names its sources.

| You build | Read |
| --- | --- |
| Motion, springs, bounce, momentum, a game loop | [references/physics.md](references/physics.md) |
| A canvas that draws every frame | [references/canvas.md](references/canvas.md) |
| A map or world that people pan and zoom | [references/map-controls.md](references/map-controls.md) |
| Chat or emotes between people in a world | [references/proximity-chat.md](references/proximity-chat.md) |
| A whiteboard or canvas people edit together | [references/whiteboard-ui.md](references/whiteboard-ui.md), then `amorphous-multiplayer` for saving |
| A live web page or web app on a board that people use, pin notes to and change | [references/whiteboard-ui.md](references/whiteboard-ui.md#html-items) |

## Rules for every animated abstract

1. Motion must not depend on the frame rate. Phones, slow laptops and headless browsers run at 20 fps or less. Test with a frame time of 50 ms, not only at 60 fps.
2. Draw static art once to an offscreen canvas. Each frame, copy it and draw only what moves.
3. Render the last known shared state at once, from `localStorage`, then replace it when the first `watch` data arrives. A world that is empty for 4 s looks broken.
4. Before you report the work, look at screenshots at desktop and phone width for overlaps: name tags, prompts, toasts, popovers and fixed buttons. Fix each overlap that you see.
5. Keep per-frame work small. Do not create gradients, fonts or arrays in the draw loop when you can make them once.
