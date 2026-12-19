# Shared boards: things everyone edits together

For a whiteboard, a canvas of notes, a mood board or a planning wall, where every person moves and edits every item. These rules come from building and load-testing such a board.

## The collection

Give the items one collection and these rules in `contract.json`, with a `bodySchema` for the item fields:

```json
{ "collections": { "shapes": { "membersCanEdit": true, "membersCanDelete": true, "mergeWrites": true,
  "bodySchema": { "type": "object", "required": ["kind", "x", "y"], "properties": { "kind": { "type": "string" }, "x": { "type": "number" }, "y": { "type": "number" } } } } } }
```

1. `membersCanEdit: true` lets people with use access change items that others made. A list such as `["x", "y"]` allows only those fields: give only what people need. Without it they change only their own items.
2. `membersCanDelete: true` lets them delete items that others made.
3. `mergeWrites: true` lets `amorphous.data.update(id, fields)` save without a revision. Only the fields you send are saved, and the last write wins for each field, so two people can move and recolour one note at the same time without a conflict.
4. The rules take effect when the version goes live. Local `serve` reads them from `contract.json`.

## Saving

1. Save each change with `update(id, { x, y })`: send only the fields that changed.
2. Save one gesture that changes several items (move a selection, paste, delete a selection, undo) with `amorphous.data.batch([...])`. Each change is `{ op: 'insert', fields }` (add `id: crypto.randomUUID()` when you need the id before the save returns), `{ op: 'update', id, fields }` or `{ op: 'delete', id }`, and may add `collection`. Up to 50 changes are saved together or not at all; split bigger gestures into batches of 50. It returns the saved records in order.
3. Draw a new item at once and save it in the background. The watch shows your own write only after the save returns. If the person edits the new item straight away, wait for that save before you send the edit.
4. A deleted item's id cannot be used again. To undo a delete, insert a copy with a new id, and update the items that pointed at the old id (an arrow's `from` and `to`).
5. Give every item a number field for its order, such as `o`, and set it to the highest `o` plus one to bring an item to the front.

## Live movement

1. While someone drags, send `amorphous.broadcast.send('drag', { ids, dx, dy })` at most every 70 ms (the limit is 20 a second). Save the final position with `batch` when they let go.
2. On other screens, draw the offset until the saved record arrives with a new revision, then drop it. Dropping it when the drag message stops makes the item jump back for a moment.
3. Show cursors with `amorphous.presence.set({ x, y })` in board coordinates, and draw them with `presence.sample(key)`. Hide a cursor's name after about 2 seconds without movement.

## Pictures

`const image = await amorphous.files.upload(file)` takes a `File` from a file input, a paste or a drop. It returns `{ id, width, height }`. Store the `id` and the size in the item, and show it with `amorphous.files.url(id)`. Local `serve` keeps uploads in `.amorphous-uploads/`.

## Size

A board of 3,000 notes loaded its records in about 0.7 s (31 requests), and a change reached another person in about 0.2 s (local test, 2026-12-19). Keep it smooth by drawing only what is on screen, and by not drawing text and shadows when the board is zoomed out below about 30%.
