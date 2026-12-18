---
name: mockmob-worktree-next-webpack
description: "In a MockMob worktree, run next build and next dev with --webpack; Turbopack fails on the linked node_modules"
metadata:
  node_type: memory
  type: reference
  originSessionId: 8fc21908-2a0a-4ff1-a06a-bbeebec1cfa3
  modified: 2026-12-18T13:19:53.385Z
---

In a MockMob worktree (for example `wt-1216-factory`), `node_modules` is a junction to the main checkout. Turbopack refuses it: `next build` ends with "Symlink [project]/node_modules is invalid, it points out of the filesystem root" (seen 18 Dec 2026). Use webpack for both:

- `node node_modules/next/dist/bin/next build --webpack`
- `node node_modules/next/dist/bin/next dev --webpack -H 127.0.0.1 -p <port>` (open it as `http://localhost:<port>`, see [[mockmob-round4-oct-2026]])

Vercel's own build is not affected. Stop the dev server before a build in the same folder (both write `.next`), and delete `.next` afterwards: it was 1.8 GB after one build, and C: is under the owner's 200 GB floor.

The factory panel can be looked at locally with real handlers and no model calls: `node scripts/factory/panel-server.mjs --db=<pglite dir> --port=4317 --heartbeat`, then the dev server with `FACTORY_DEMO=1 FACTORY_LOCAL_PORT=4317`. One process per PGlite directory.
