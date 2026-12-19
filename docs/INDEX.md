# Cross-package documentation index

For application setup and public APIs, start with the [Effront README](../README.md).
For framework maintenance, choose the reference below that matches your change.

## Shared architecture and operations

| Maintainer task                                  | Reference                          |
| ------------------------------------------------ | ---------------------------------- |
| Change core, Vite, or Cloudflare boundaries      | [Workers architecture](WORKERS.md) |
| Select unit, integration, browser, or HMR checks | [Test boundaries](TESTING.md)      |
| Prepare package versions or publication          | [Release policy](PUBLISHING.md)    |
| Evaluate a deferred feature or host adapter      | [Roadmap](ROADMAP.md)              |
| Compare or incorporate upstream changes          | [Upstream provenance](UPSTREAM.md) |

## Owner-specific guides

- [Alchemy integration](../packages/alchemy/docs/INTEGRATION.md): native construction, host context, and local profile boundaries.
- [Page View Transitions](../packages/core/docs/VIEW-TRANSITIONS.md): core navigation and transition semantics.
- [Markdown implementation](../packages/markdown/docs/IMPLEMENTATION.md): collection flowcharts, rendering boundaries, and packaging mechanics. Consumer instructions belong in the [published Markdown guide](https://effront.totto2727.dev/en/guide/markdown) and [API reference](https://effront.totto2727.dev/en/api-reference/markdown).
- [External Gitignore generator](https://www.npmjs.com/package/@totto2727/gitignore-patterns): the separately maintained dependency used by repository formatting and lint configuration.
- [Documentation-site authoring](../app/docs/docs/AUTHORING.md): page and implementation-excerpt maintenance.

## Formal specifications

- [Routing and Server Functions](../specs/routing-and-serverfn.fsl): HTTP routing, Server Function origin/error boundaries, SSR/Flight selection, and request-scope lifetimes.
- [Alchemy runtime projection](../specs/alchemy-runtime-projection.fsl): Cloudflare Worker deployment/runtime graph separation, capability capture, and denylist projection.

Use [AGENTS.md](../AGENTS.md) for current development commands.
