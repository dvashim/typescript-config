# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`@dvashim/typescript-config` publishes shareable tsconfig presets. The published artifact is the hand-written JSONC in `dist/`, committed to git: there is no build step, and the only `.ts` files are test fixtures in `tests/`. TypeScript >= 7 is a peer dependency.

Presets in `dist/` (each `extends` its parent):

```text
tsconfig.base.json                  extra strictness, verbatimModuleSyntax, erasableSyntaxOnly, target/lib es2025
├── tsconfig.node.json              types: ["node"], noEmit
├── tsconfig.lib-dev.json           declaration(+Map), sourceMap, composite, isolatedDeclarations, .ts→.js import rewriting
│   └── tsconfig.lib-prod.json      drops both maps; removeComments, stripInternal
└── tsconfig.app-react.json         DOM libs, jsx: react-jsx, noEmit
    └── tsconfig.app-react-vite.json  types: ["vite/client"]
```

Each preset is a `package.json` `exports` subpath named after its file (`./lib-dev`; base is `.`). The presets rely on TypeScript 7 defaults instead of restating them (full list: README → Options → Base). The one that matters most is `types: []`, which stops ambient `@types/*` from loading, so leaf presets set their own `types`. Exception: `target`/`lib` stay pinned to `es2025` even though that is the current default, because the default follows the newest ECMAScript edition. Don't remove them.

## Commands

- `pnpm run check` — runs `check:format` (Biome), `check:publint` (`publint --strict`, warnings fail), and `check:ts` concurrently with interleaved, prefixed output; read all three.
- `pnpm exec biome format --write .` — fix formatting.
- `pnpm run check:ts` — `tsc -p` on every `tests/*.json`, stopping at the first failure.
- `pnpm exec tsc -p tests/tsconfig-test.<preset>.json` — check one preset (`tsc` needs `pnpm exec` outside scripts). `--showConfig` prints the resolved options, including implied ones (`isolatedModules`, `preserveConstEnums`) that must not be copied into README tables.

pnpm is pinned by `packageManager`, Node 24 by `.node-version`.

## Tests

`check:ts` picks up every `tests/*.json`:

- `tsconfig-test.<preset>.json` extends a preset and type-checks `tests/src/test.ts`. Keep that fixture free of ambient globals: presets load different ones (Node, DOM, none), and `skipLibCheck` would hide a clash.
- `tsconfig-emit.lib-{dev,prod}.json` emit `tests/src-emit/` into the gitignored `tests/out/`. The fixture must keep a relative `.ts`-extension import, a type-only import, an `@internal` export, and explicitly annotated exports. The check only proves emit succeeds, so after changing an emit option inspect `tests/out/`: `secret` must be absent from `lib-prod/util.d.ts`, and emitted imports must end in `.js`.
- Base deliberately sets neither `noEmit` nor `outDir`. The test configs add `noEmit` (plus `composite: false` for lib-*) locally; never move that into `dist/`.

## Changing presets

`dist/*.json` groups options under `// <section>` comments named after the TSConfig reference sections (Type Checking, Modules, Emit, …). Adding or renaming a preset takes, in one change: the `dist/` file, the `exports` entry, its `tests/` config(s), README updates, and a changeset.

`README.md` is spec-governed (`openspec/specs/package-readme/spec.md`; read it before larger edits). Update it with every preset change:

- Options tables mirror the JSON exactly, in the same order.
- The specifier table matches `exports`, and the table of contents stays complete.
- The list of TS 7 defaults the presets rely on appears once, in Options → Base; elsewhere, link to it.
- Each preset lists the companion packages consumers must install.
- Quoted errors must be ones `tsc` really emits; reproduce them before quoting.

`openspec/specs/preset-validation/spec.md` sets what tests and CI must cover. Rationale for past decisions is in `openspec/changes/archive/*/design.md`.

## Changesets and releases

- Every `dist/` change needs a changeset. Anything that can surface new type errors in consuming projects is a major, and raising the TypeScript floor also adds a row to README → Compatibility. Behavior-neutral cleanups are patches.
- An `up` branch (periodic dependency and tooling bumps) ends with a separate `chore: add changeset for up branch` commit adding a patch `.changeset/up.md`. CI-, test-, and spec-only changes get none. README-only changes need one only if npm should show the new README before the next release.
- Changesets writes `CHANGELOG.md` and the `version` field; never edit them by hand.
- On `main`, `release.yml` opens or updates the "Version Packages" PR while changesets are pending. Merging that PR runs `pnpm run check` and publishes through npm trusted publishing (OIDC; there is no `NPM_TOKEN`).
- The Changesets CLI (v3) and `changesets/action` (v2) are version-locked: upgrade their majors together.

`pnpm run changeset` is interactive, so write the file directly:

```markdown
---
"@dvashim/typescript-config": patch
---

Update development dependencies and pnpm

- **Deps:** Bump `vite` to ^8.4.2
- **Tooling:** Bump pnpm to 12.29.0
```

## Dependencies

- pnpm's `minimumReleaseAge` gate (24 h default, not configured in-repo) holds back fresh releases, so a same-day version can silently resolve to an older one. If a too-young version gets into the lockfile, installs and scripts all fail with `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION`. To recover, fix the specifier in `package.json`, restore `pnpm-lock.yaml` from git, and run `pnpm install`. Don't use `pnpm add` for this: it can pin a too-young version.
- Dependabot (weekly, grouped) treats this published package as a library and widens ranges, so its npm PRs change only `pnpm-lock.yaml`. In the next `up` branch, raise the `package.json` specifiers by hand, run `pnpm install`, and bump pnpm, which Dependabot never does. The `packageManager` field (version + sha512) and the lockfile's `packageManagerDependencies` change together.
- Keep the `typescript` devDependency range textually different from the peer range (`>=7.0.0`); Dependabot rewrites a `peerDependencies` line identical to the devDependency line it updates.
- Under pnpm 12, `pnpm-lock.yaml` is two YAML documents (`packageManagerDependencies` first). That is expected; never hand-edit it.
- There is no `pnpm-workspace.yaml`. pnpm 12 fails hard on unrecognized settings in it, so add one only with settings the pinned pnpm supports.

## CI and conventions

- `check.yml` runs `pnpm run check` on PRs to `main` and pushes to `main`. Its `peer-typescript` matrix re-runs `check:ts` on `typescript@7` and `typescript@latest`. When a new major takes over `latest`, add an explicit entry for the one it replaced; if the peer range gets an upper bound, replace `latest` with every admitted major.
- Pin every action to a full commit SHA with a `# vX.Y.Z` comment, and set `persist-credentials: false` on every `actions/checkout`.
- `biome.json` turns off Biome's Markdown formatter because tools write `CHANGELOG.md`, `.changeset/`, `openspec/`, and `.agents/`, and their output would fail `check:format`. Before re-enabling it, exempt those paths.
- Biome formats YAML, including the files OpenSpec generates; it skips `pnpm-lock.yaml` by itself. `biome.json` sets `quoteStyle: "single"` for YAML because `@dvashim/biome-config` deliberately leaves YAML at Biome's defaults, which use double quotes. Don't set `bracketSpacing` here, not even to its default `true`: written out, it adds spaces inside YAML lists (`[ '7', 'latest' ]`).
- The OpenSpec CLI generates the skills in `.agents/skills/` (`.claude/skills/` symlinks to them). Don't hand-edit them; after a CLI upgrade, run `openspec update`.
- Commits follow Conventional Commits, e.g. `feat(dist)!:`, `refactor(dist):`, `build(deps-dev):`, `ci:`, `docs:`, `chore(openspec):`.
