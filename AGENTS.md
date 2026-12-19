# Effront

React Server Components framework on Cloudflare Workers, Node.js, and Bun with request-scoped Effect services, typed Server Functions, and Vite+ builds.

## Commands

Run from the repository root with current Node.js LTS, pnpm (`packageManager`), and `vp` on `PATH`:

- `vp install` / `vp install --frozen-lockfile`: Install workspace dependencies (pnpm is the only package manager).
- `vp exec --filter "./packages/*" -- vp pack`: Build package `dist/` outputs in workspace dependency order. Run this before `check`, `test`, or consumers (use `vp exec`, never `vp run`, because `vp run` scans consumers before `dist/` exists).
- `vp run fix`: Apply Vite+ formatting and safe lint fixes.
- `vp run check`: Run formatting, lint, and type checks across the workspace.
- `vp run test`: Run unit and integration tests (`vp test run packages/<name>` for a single package). Browser E2E suites run inside `tests/e2e-*` with `vp run test`.

## Runtime and build boundaries

- Core (`packages/core`) exposes host-neutral native Effect HTTP (`src/http.ts`) and a compatibility Web Fetch boundary (`src/workers.ts`). Provider-specific code belongs in adapters, never core.
- Keep browser, RSC (`react-server` condition only), SSR, and tooling graphs separate. Scope application services per request with a fresh `Layer.makeMemoMap`, and keep the scope open until streaming bodies finish or cancel; never serialize host bindings into Flight/HTML.
- Formal runtime contracts live in `specs/*.fsl` (`routing-and-serverfn.fsl`, `alchemy-runtime-projection.fsl`). Keep them aligned with implementation changes and verify with `fslc check` / `fslc verify`.
- Do not create `index.ts` / `index.tsx` barrel files; map explicit public subpaths directly to responsibility-named modules.
- Target current Node.js LTS and current Bun only (no legacy compatibility shims). Automated local checks must not require Cloudflare authentication or remote services.

## Packaging and dependency rules

- Manage all external dependency versions in the shared `pnpm-workspace.yaml` catalog (`catalog:` in manifests, caret ranges, no exact pins; internal links use `workspace:`, public Vite peers stay `"*"`). Keep all `packages/*` libraries at the same release version.
- Retain `pnpm-workspace.yaml` official `vite@*`/`vitest@*` overrides and Effront's intentional omission of `minimumReleaseAge`.
- Use path-qualified Effect service IDs, `Effect.fnUntraced` for internals, `Effect.fn` for public APIs/examples, typed failures for input/I/O, and `TypeError` only for violated wiring invariants.
- Push and open PRs only in `totto2727-org/effront`, never upstream. Keep scratch evidence under ignored `tmp/`, and never publish or deploy without explicit approval.

## Nested guides and references

- [Documentation site](app/docs/AGENTS.md): Alchemy dev server, EN/JA parity, and architecture excerpt tests.
- [Examples](examples/AGENTS.md): Starter parity and per-platform run commands.
- [Alchemy adapter](packages/alchemy/AGENTS.md): Deployment/runtime entry split and Cloudflare profile rules.
- [Cross-package docs index](docs/INDEX.md): `WORKERS.md`, `TESTING.md`, `PUBLISHING.md`, `ROADMAP.md`, `UPSTREAM.md`, and package-owned `docs/`.
