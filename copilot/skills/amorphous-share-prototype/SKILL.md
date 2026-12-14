---
name: amorphous-share-prototype
description: Put a static web prototype from this repository (an HTML, CSS and JavaScript folder) online as a private Amorphous app that teammates open from a link and try on their own phones, with no hosting setup. Use when someone wants to share a mockup, demo or design spike from the repo for feedback.
---

# Share a prototype from this repository

Host an existing front-end prototype as an Amorphous app, so the people the person invites can open it from a link, sign in and try it. The repo stays the source; the app is a copy for feedback.

## 1. Find the prototype

1. Ask which folder holds it, or find candidates: folders with an `index.html` that are not build output or `node_modules`.
2. If it needs a build step, ask before running the repo's build script (for example `npm run build`), then use the output folder.
3. Stop and say why if it needs its own server, a framework dev server, or more than one HTML page.
4. List what will be uploaded: the HTML, CSS and JavaScript files, local images, every outside URL it loads (CDN scripts, fonts, APIs), and the files you will skip. Upload nothing until the person says yes.

## 2. Map it to Amorphous

Call `get_build_guide` once. Then map the prototype:

1. One `index.html`, one `styles.css`, one `app.js`. Extra JS modules and SVGs become `files` with `text`; images go in `add_images`.
2. Each CDN script that is an npm package goes in `add_libraries`, with its import changed to the package name. Each other outside origin goes in `add_sites` with what it is for.
3. `localStorage` data that other people should see becomes shared records; each person's own data becomes private records. Purely visual state stays as it is.

## 3. Create, fix and publish

1. Call `create_app` with `name`, `html`, `css`, `js` and `files`, without `publish`.
2. Call `save_app` once with `add_libraries`, `add_sites`, `add_images`, a short `note` and `publish: true`.
3. Read `check` in the `save_app` result. Fix each blocked item with another `save_app` and publish again. If a file is over a size limit, tell the person which file and its size.
4. Compare the live app with the local prototype at phone and desktop width if you can, and say what differs.

## 4. Share it (only after a yes)

Ask who should try it and whether they may only look (view) or also add data (use). Then call `invite_people`.

## 5. Update it later

When the prototype changes in the repo, call `get_app`, send the changed files with `save_app` and a `note` that says what changed, and pass `publish: true` only if the person wants testers to see it now.
