# @effront/alchemy

## Commands

After root `vp install` and `vp exec --filter "./packages/*" -- vp pack`:

- `vp test run packages/alchemy` (from root): Unit tests for lazy construction, context filtering, Vite composition, and runtime projection.
- `vp run test` (from `tests/e2e-alchemy/`): Auth-free local workerd + KV browser acceptance.
- Official Alchemy CLI (`alchemy dev`) requires a user-configured Cloudflare profile (`vp exec alchemy profile edit --profile default --add Cloudflare`); never fabricate credentials or force a shared `ALCHEMY_STAGE`.

## Rules

- Keep `src/cloudflare/deployment.ts` free of runtime RSC/application value imports; `src/cloudflare/runtime.ts` is the `react-server` entry, and `cloudflare/application` stays isolated from explicit-loader consumers.
- Capture only non-host application capabilities (`omitHostServices`) during construction; merge live request services over captured references at request time and acquire application layers per request.
- Register `effront({ application })` before `effrontAlchemy({ worker })` without importing `@effront/vite` or setting `vite.main`; keep `src/cloudflare/runtime-projection.ts` as a deployment denylist that leaves `optimizeDeps` untouched.
- Formal contract: [specs/alchemy-runtime-projection.fsl](../../specs/alchemy-runtime-projection.fsl). Detailed architecture: [docs/INTEGRATION.md](docs/INTEGRATION.md).
