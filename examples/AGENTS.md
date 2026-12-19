# Effront examples

## Commands

Run root `vp install` and `vp exec --filter "./packages/*" -- vp pack` before running any example:

- `node/`, `bun/`: `vp dev` for Vite dev; `vp build && vp run start` for native production (`PORT`/`HOST` override defaults).
- `cloudflare/`: `vp dev` for dev; `vp build` then `vp exec wrangler dev --config dist/rsc/wrangler.json --local` for built Worker.
- `alchemy-cloudflare/`, `basic/`, `loading/`, `markdown/`, `check-in/`, `streaming-feed/`: `vp run dev` (invokes `alchemy dev`; never bare `vp dev`).
- Auth-free browser checks live in `../tests/e2e-{alchemy,check-in,streaming-feed,server}/` via `vp run test`.

## Rules

- Keep `src/entry.effront.tsx` byte-identical across the four minimal starters (`node/`, `bun/`, `cloudflare/`, `alchemy-cloudflare/`) with only one heading and host wiring.
- Export the application directly from `src/entry.effront.tsx` (no re-export-only `entry.client.ts`).
- Native Alchemy consumers register `effront({ application })` and `effrontAlchemy({ worker })` separately and use `makeApplicationHttpEffect<typeof application>()` with a type-only application import (or an explicit deferred loader).
- Standalone Workers examples stay free of Alchemy; Node/Bun keep `entry.rsc.ts` separate from `entry.server.ts` and never start the production listener during Vite dev.
