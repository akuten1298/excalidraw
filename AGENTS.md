# AGENTS.md

## Cursor Cloud specific instructions

### Services

| Service | Command | Port | Notes |
|---------|---------|------|-------|
| Vite Dev Server (excalidraw-app) | `yarn start` | 3001 | Only required local service. All packages resolve via Vite aliases at dev time. |

### Development commands

Refer to `CLAUDE.md` and root `package.json` scripts for the full list. Key commands:

- `yarn start` — starts Vite dev server on port 3001
- `yarn test:update` — run all tests (non-interactive, updates snapshots)
- `yarn test:typecheck` — TypeScript type checking
- `yarn test:code` — ESLint (max 0 warnings)
- `yarn fix` — auto-fix formatting + lint

### Gotchas

- The `yarn start` command first runs `yarn` (validates/installs deps) inside `excalidraw-app/` before launching Vite, so first startup takes a few extra seconds.
- TypeScript 5.9.3 is used, which is newer than what `@typescript-eslint` officially supports. Warnings about unsupported TS versions are expected and harmless.
- The `caniuse-lite` browserslist data may be outdated; warnings can be ignored for development.
- Firebase config warnings in test output (`Error JSON parsing firebase config`) are expected in local dev/CI since `VITE_APP_FIREBASE_CONFIG` is not set.
- No pre-build of packages is needed for local development — Vite resolves them via path aliases.
- External services (WebSocket collab server, Firebase, AI backend) are optional and the app degrades gracefully without them.
