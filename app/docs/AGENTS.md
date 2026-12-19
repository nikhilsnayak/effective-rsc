# Effront documentation site (`app/docs`)

## Commands

Run root `vp install` and `vp exec --filter "./packages/*" -- vp pack` first, then from `app/docs/`:

- `vp run dev`: Start the Alchemy-managed docs server at `http://localhost:1339` (do not use bare `vp dev`).
- `vp run test:browser`: Build and test the site against an auth-free local host (traces go to ignored `tmp/`).
- Root `vp run check` and `vp run test` cover colocated content, rendering, and source-excerpt tests.

## Rules

- Author English first in `src/content/en/`, then translate to Japanese in `src/content/`; keep catalogs, heading IDs, and examples aligned across `/en` and `/ja` with no cross-locale fallback.
- Architecture excerpts are authored exact source selections checked against both current source and historical baseline; never read the filesystem, run Git, or fetch GitHub during page rendering.
- Keep DocsShell/sidebar/search/scroll persistent across route changes (transition only the Page article), and register `effront()` and `effrontAlchemy()` separately.
- See [authoring guide](docs/AUTHORING.md) for page structure, navigation, and baseline updates.
