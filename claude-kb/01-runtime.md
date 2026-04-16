# 01 — Runtime & Build Environment

## Runtime

- **Bun** — the sole runtime. Located at `~/.bun/bin/bun`.
- Run command: `~/.bun/bin/bun run dist/cli.js`
- **NEVER** use `node` or `npm` for anything in this project.

## Language

- TypeScript, strict mode, ESNext target
- `tsconfig.json`: `noEmit: true` — type checking only, no compiler output
- Bun handles all TS compilation at runtime
- `"type": "module"` in package.json (ESM)

## Build Artifact

- `dist/cli.js` — single bundled file (~24MB), all dependencies inlined
- No build scripts in `package.json` — this is by design
- `node_modules` state is irrelevant for running — everything is in the bundle
- Uses `bun:bundle` for build-time features: `import { feature } from 'bun:bundle'`

## Hard Rules

1. NEVER suggest `node`, `npm run`, or `npm install`
2. NEVER suggest running `tsc` — `noEmit: true` means no compiler output
3. If you need to run the CLI: `~/.bun/bin/bun run dist/cli.js`
4. Package.json has no `scripts` field by design — do not suggest adding one
5. The `bun:bundle` module is Bun-specific — `feature()` enables compile-time dead code elimination
