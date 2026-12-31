# AGENTS.md

Guidance for working in **clean-text-utils**, a zero-bloat TypeScript text
utility library published to npm.

## Commands

- **Build:** `npm run build` (`tsup`, outputs CJS + ESM + `.d.ts`/`.d.mts` to `dist/`)
- **Unit tests:** `npm test` (`vitest run`) | watch: `npm run test:watch` | single: `npx vitest run -t "<pattern>"`
- **Typecheck:** `npm run typecheck` (`tsc --noEmit`)
- **Lint / format:** `npm run lint` (`biome check`) | `npm run format` (`biome format --write`)
- **Package smoke test:** `npm run test:package` (`node scripts/package-smoke.mjs`, requires build)
- **Size and export checks:** `npm run size`, `npm run size:consumer`, `npm run check:package` (`publint` + `attw` + dry-run pack)
- **Full verification pipeline:** `npm run check` (runs lint, typecheck, test, build, test:package, size, size:consumer, check:package, audit)

## Architecture

TypeScript library (ES2022 target, Node >= 18) exposing direct named functions
and four backward-compatible namespaced groups: `get`, `is`, `strip`, and
`replace`.

- **Entry points:** `src/index.ts` exports named, default, and namespace APIs. Thin wrappers under `src/entries/` define tree-shakable subpath exports configured in `tsup.config.ts` and `package.json` `exports`.
- **Module assembly:** `src/module/clean-text-util.ts` wires utility functions into the `IModule` namespace object.
- **Utilities (`src/util/`):** `text-util.ts` implements most string helpers as `ITextUtils`; standalone modules (`checksum.ts`, `diacritic.ts`, `emoji-regex.ts`, `reverse.ts`, `strip-bom.ts`, `strip-gutenberg.ts`) are imported individually.
- **Types (`src/definitions/`):** `module.ts` (`IModule` public API) and `utils.ts` (`ITextUtils` internal helper contract).
- **Tests:** Vitest suites in `src/__tests__/` (`clean-text-utils.test.ts`, `exports.test.ts`) cover namespace and direct exports; `scripts/package-smoke.mjs` validates built ESM/CJS root and subpath imports.

## Linting, size budgets, and CI

- Biome checks and formats `src/`, `scripts/`, and `tsup.config.ts` (`biome.json`).
- Keep bundle size within `.size-limit.json` and `scripts/check-consumer-size.mjs` budgets; when adding a subpath export, update `src/entries/`, `tsup.config.ts`, `package.json` (`exports` and `check:package` entrypoints), and smoke tests.
- GitHub Actions:
  - `.github/workflows/ci.yml`: lint, typecheck, build, package smoke tests, and unit tests on Node 20/22, plus a Node 22 package job (`size:consumer`, `check:package`, `npm audit`).
  - `.github/workflows/size.yml`: PR bundle size check.
  - `.github/workflows/publish.yml`: publishes to npm on pushes to `master` when `package.json` version is unpublished.
