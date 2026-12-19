# Whiteboard controls and layout

For a new whiteboard, start from the `whiteboard` starter (it has all of this, the rules for shared editing, live HTML items and templates) and change it; build one from scratch only when the person wants something different.

What a whiteboard needs to feel finished, on a computer and on a phone. Pan and zoom follow [map-controls.md](map-controls.md). These values come from a working board, revised after two rounds of outside design review against FigJam, tldraw and Miro (2026-12-19).

## Layout

1. One toolbar, centred at the bottom: select, hand, sticky note, text, shape, arrow, pen, eraser, image. Tool buttons are 44 × 44 px, with a single-letter shortcut each (V, H, S, T, R, A, P, E, I).
2. Undo and redo in the bottom-left corner, zoom (−, %, +, show everything) in the bottom-right.
3. When something is selected, a style bar floats 12 px above it (below it when above would cover more items): colours, then the kind's own options (shape type, text size, line width), then bring to front, send to back, duplicate, delete.
4. Leave the top-right 96 × 48 px for the Amorphous buttons. The board's name and the people here go top left.
5. An empty board shows one card in the middle with a short line and an "Add a sticky note" button.

## Phone

1. Keep one row of controls above the toolbar. The style bar replaces the undo and zoom row while something is selected. Drop the hand tool (one finger on empty board pans) and the eraser (delete is in the style bar), so the toolbar fits 390 px.
2. Colours sit behind one colour button that opens the swatches in the same bar.
3. Open at a readable zoom (about 60%) on the top-left group of items, not on the whole board at 20%. "Show everything" still fits the whole board.
4. Zoomed out below about 45%, hide handles and the style bar, and let a tap on an item zoom to it.
5. Two fingers pinch and pan at any time. Double-tap opens an item for typing or adds a note.

## Interaction

1. Zoom from 10% to 400%, at the cursor or the centre of the pinch. Hide the dot grid's detail below about 25%.
2. Selection: a 2 px blue outline, 8 px white square handles with a 24 px hit area (44 px on touch). Text boxes get only left and right handles.
3. Snap edges and centres to other items within 6 screen px, and show a guide line. Hold Alt to move freely.
4. Arrow ends attach to the item under the pointer and follow it when it moves.
5. Keyboard: Delete, ⌘Z / ⇧⌘Z, ⌘D duplicate, ⌘A, arrows nudge 1 (10 with Shift), [ and ] change the order, Enter edits, Escape leaves. Copy and paste work between boards through the clipboard.
6. Paste or drop images onto the board; show the picture at once while it uploads.

## HTML items

A board can hold live HTML that is part of the abstract: a landing page under discussion, a mockup, a chart, a form, a small tool. People zoom into it like any item, and it stays crisp because it is real HTML.

1. The source is a JS module in the abstract's `html/` folder (abstracts hold images and JS modules, not `.html` files), such as `html/landing.js`. It exports `html` (markup), optional `css`, optional `width` (its natural width in px, default 1280), and optional `mount(root)`, which adds behaviour and may return a cleanup function.
2. The board item is a record `{ kind: 'html', src: 'html/landing.js', x, y, w }`. The board imports the module, draws it in its own shadow root at its natural width, and scales it to `w`; its height follows the content. Accept only `src` paths in `html/` that end in `.js`, so a record cannot make the board run another module of the abstract.
3. It is the abstract's code: people change it by changing the file and publishing, not through records. Check for a new live version with `amorphous.versions.list()` (the entry with `isLive`) about every 15 seconds, and import the module again from that version's files path, so open boards update without a reload.
4. It is live, like a website: with the select tool, clicks, typing, links, hover and animations go to the HTML, and keys typed in it never reach the board's shortcuts. Give it a window bar above the HTML to move and select it. With any other tool (pen, note, hand, or Space held), the board takes the pointer, so people can draw and drop notes on it.
5. Notes can pin to a part of it: on drop, take the smallest meaningful element under the note's centre (an element with an `id` or `data-section`, a section, a heading, an image or a button), store `pin: { item, sel, dx, dy }` (accept only the simple selector shapes you write: `#id`, `[data-section="…"]` and `tag:nth-of-type(n)` steps), and place the note at that element's position plus the offset whenever the board draws. Give the HTML's sections `data-section` names so pins survive edits.
6. When the workshop is done, an html item can become its own abstract. Offer "Make it its own abstract" on a selected html item: a "Make it now" button that opens `<app origin>/from-board/<board id>?file=<src>&name=<name>` (one click: a new abstract that shows the module full page), plus the words for the person to ask their AI. By hand or by AI: MCP `create_app` with `from_board: { abstract_id, file }`, or `amorphous-cli create --from-board <board> --file html/<name>.js`. Then apply the notes under Decided and make it work on phones.

## Design workshops, both ways

1. From an existing abstract: `<app origin>/workshop/<abstract id>` (also "Run a design workshop" in the Amorphous panel and "Design workshop" in the abstract's settings), MCP `create_app` with `workshop_of`, or `amorphous-cli create --workshop <abstract>`. It makes a new Whiteboard with the abstract's live page in the middle as a working html item (its own `app.js` runs against the item; its data stays in the original), I like, I wish, What if and Decided columns, and a welcome card. The module exports `origin: { abstractId, name }`; decided changes are made in that abstract, not on the board.
2. From a board: see HTML items, step 6.

## Opening and welcome

1. Every open starts centred on the board's content (fit everything), then fits once more when html items know their real height, unless the person has already moved the view.
2. A board can greet people with a welcome card from a module such as `welcome.js` exporting `{ eyebrow, title, body, steps: [{ title, text, tags: [{ label, color }] }], button }` (or `null`): what the board is for in one line, then up to three short numbered steps, with tags in the colours of the board's columns. Show it once per person and browser, keyed by the message, so a changed message shows again. Put the owner's words in it when they ask for a welcome message. Below the button, link to the platform's own start-from link (`#amorphous-activity-start`, present only when the person may copy the abstract) so people can make their own board like it.

## Templates

Offer starting layouts on an empty board from a data module, such as `templates.js` exporting `[{ id, name, items }]`. Items are board records without ids, positioned relative to the layout; a `key` lets an arrow name its ends with `from` and `to`. Add a template's items with one `amorphous.data.batch`, centred on the view. A template can include html items, so a board abstract can ship its own HTML and the layout that uses it.
