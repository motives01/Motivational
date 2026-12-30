# Notes for agents

## Layout

- `public/index.html`: the whole front end (styles, markup, script). Only `public/` is published.
- `netlify/functions/videos.mts`: `GET /api/videos`, the shared list.
- `netlify/functions/publish.mts`: `POST /api/publish`, open to every visitor by design.
- `netlify/functions/remove.mts`: `POST /api/remove`, removes or (`undo: true`) restores. Checks `REMOVE_PASSWORD` on the server.
- `db/schema.ts`: table definition. `db/videos.ts`: section list and helpers shared by the functions.
- `netlify/database/migrations/`: generated migrations, applied by Netlify on deploy. The second one seeds the starting list.

## Decisions

- The database is the only source of truth. The list used to live in `localStorage`, which is why visitors never saw each other's videos. Do not bring that back, even as a cache.
- `localStorage` holds only each visitor's look (`look`: background, colour, video size). Text on the accent colour uses `--ink`; accent-coloured text and outlines use `--mark`, so they stay readable on the light background.
- Removal is a soft delete (`removed_at`), so Undo restores a video in its original place. List order is by `id`.
- A partial unique index stops the same video being live twice in one section.
- Publish and remove are separate functions because rate limits apply per function.
- Open pages poll every 15 seconds while visible. `draw()` patches the list in place when the section and edit mode are unchanged, to keep focus and scroll.
- Sections are listed in both `public/index.html` and `db/videos.ts`. Change both.
- Never put the password in the page, the repository or logs.

## Schema changes

Edit `db/schema.ts`, then run `npx drizzle-kit generate --name <what_changed>`. Never edit an applied migration.
