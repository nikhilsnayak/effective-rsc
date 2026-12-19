# @effront/server

Serve Effront pages and static assets on Node.js or Bun with native Effect HTTP.

## Usage

Use the [Node.js guide](https://effront.totto2727.dev/en/platforms/node) ([日本語](https://effront.totto2727.dev/ja/platforms/node)) or [Bun guide](https://effront.totto2727.dev/en/platforms/bun) ([日本語](https://effront.totto2727.dev/ja/platforms/bun)) to create, build, and run a native HTTP application.

## Key features

- Serve streamed pages and static assets with a request-scoped native Effect HTTP listener.
- Connect Vite development and preview to Node-compatible middleware.

## Prerequisites

Use the current Node.js LTS and matching Effect platform packages. The Bun production host requires the current Bun release. See the [runtime requirements](https://effront.totto2727.dev/en/api-reference/server) ([日本語](https://effront.totto2727.dev/ja/api-reference/server)).

## Setup

Use the [Node.js setup](https://effront.totto2727.dev/en/platforms/node#setup) ([日本語](https://effront.totto2727.dev/ja/platforms/node#setup)) or [Bun setup](https://effront.totto2727.dev/en/platforms/bun#setup) ([日本語](https://effront.totto2727.dev/ja/platforms/bun#setup)) for host entries, assets, and dependencies.

## API

The [server API reference](https://effront.totto2727.dev/en/api-reference/server) ([日本語](https://effront.totto2727.dev/ja/api-reference/server)) covers `serve`, `effrontServer`, asset mounts, and static HTTP behavior.
For advanced consumers who configure custom entries and Effront developers, the [package-specific note](../vite/docs/SCHEMA-JIT.md) explains RSC entry alignment with Vite's Effect Schema JIT registration.

## Development

Refer to [development instructions](../../AGENTS.md).

## License

[MIT License](LICENSE).

_This README was generated from the [share-artifact skill](https://raw.githubusercontent.com/totto2727-org/agent/refs/heads/main/plugins/totto2727-coding/skills/share-artifact/SKILL.md) and [README template](https://raw.githubusercontent.com/totto2727-org/agent/refs/heads/main/plugins/totto2727-coding/skills/share-artifact/readme/template.md)._
