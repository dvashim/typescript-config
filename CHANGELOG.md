# @dvashim/typescript-config

## 5.0.15

### Patch Changes

- [#163](https://github.com/dvashim/typescript-config/pull/163) [`7946eb1`](https://github.com/dvashim/typescript-config/commit/7946eb1d178a891be0146619274e062b50c1c847) - Update Biome config and format YAML with Biome
  
  - **Deps:** Bump `@dvashim/biome-config` to 1.26.0, and pin it and `@biomejs/biome` to exact versions
  - **Tooling:** Turn Biome's YAML formatter back on, with single quotes

## 5.0.14

### Patch Changes

- [#161](https://github.com/dvashim/typescript-config/pull/161) [`a14783f`](https://github.com/dvashim/typescript-config/commit/a14783fe5445f96c44fbbf633155e476f73bf6ab) - Update development dependencies and pnpm
  
  - **Deps:** Bump `@biomejs/biome` to ^2.6.12
  - **Deps:** Bump `@dvashim/biome-config` to ^1.23.1
  - **Deps:** Bump `typescript` to ^7.1.2
  - **Deps:** Bump `vite` to ^8.4.6
  - **Tooling:** Bump pnpm to 12.31.0

## 5.0.13

### Patch Changes

- [#155](https://github.com/dvashim/typescript-config/pull/155) [`fcfdc46`](https://github.com/dvashim/typescript-config/commit/fcfdc4674ec33f7c0993abd2e8b14722561f7f0f) - Update development dependencies
  
  - **Deps:** Bump `@biomejs/biome` to ^2.6.11 and `@changesets/cli` to ^3.2.0

## 5.0.12

### Patch Changes

- [#153](https://github.com/dvashim/typescript-config/pull/153) [`99060d1`](https://github.com/dvashim/typescript-config/commit/99060d14b491e62dce9e83aaacdd94294a0ba709) - Update development dependencies and pnpm
  
  - **Deps:** Bump `@biomejs/biome` to ^2.6.10, `@changesets/changelog-github` to ^2.0.1, `@changesets/cli` to ^3.1.0, `@types/node` to ^26.6.12, and `vite` to ^8.4.2
  - **Tooling:** Bump pnpm to 12.29.0

## 5.0.11

### Patch Changes

- [#147](https://github.com/dvashim/typescript-config/pull/147) [`99d046d`](https://github.com/dvashim/typescript-config/commit/99d046ddd2f7587fe769389666245f952df40e8d) - Update development dependencies and pnpm
  
  - **Deps:** Bump `@biomejs/biome` to ^2.6.7, `@dvashim/biome-config` to ^1.22.0, `@types/node` to ^26.6.6, `publint` to ^0.3.25, and `vite` to ^8.3.8
  - **Tooling:** Bump pnpm to 12.18.0 and turn off Biome's Markdown and YAML formatters

## 5.0.10

### Patch Changes

- [#139](https://github.com/dvashim/typescript-config/pull/139) [`6af0175`](https://github.com/dvashim/typescript-config/commit/6af01756c80307d07a0882ff9b592f97ddbe667c) - Update development dependencies and pnpm
  
  - **Deps:** Bump `@biomejs/biome` to ^2.5.14, `@changesets/cli` to ^3.0.3, `@dvashim/biome-config` to ^1.18.0, `@types/node` to ^26.6.2, and `vite` to ^8.3.1
  - **Tooling:** Bump pnpm to 12.6.0

## 5.0.9

### Patch Changes

- [#134](https://github.com/dvashim/typescript-config/pull/134) [`39cbd74`](https://github.com/dvashim/typescript-config/commit/39cbd7428e249fdf663b62c4c14c67e0fd7e8568) - Update development dependencies and move to pnpm 12
  
  - **Deps:** Bump `@biomejs/biome` to ^2.5.13, `@changesets/changelog-github` to ^1.0.1, `@changesets/cli` to ^3.0.2, `@dvashim/biome-config` to ^1.17.0, `@types/node` to ^26.5.1, and `vite` to ^8.3.0
  - **Tooling:** Bump pnpm to 12.4.1 (the lockfile is now two YAML documents) and remove the stale `pnpm-workspace.yaml` — its `allowBuilds` entry targeted esbuild, which is no longer in the dependency graph
  - **Tests:** Make the type-check fixture self-contained — the old `globals.d.ts` redeclared `console` on top of the DOM and Node types, an error that only `skipLibCheck` was hiding

## 5.0.8

### Patch Changes

- [#129](https://github.com/dvashim/typescript-config/pull/129) [`6903573`](https://github.com/dvashim/typescript-config/commit/69035734dfcd201c1ff32ed5f954c9984ab4621d) - Update development dependencies
  
  - **Deps:** Bump `@biomejs/biome` to ^2.5.11, `@dvashim/biome-config` to ^1.16.0, `@types/node` to ^26.4.0, and `vite` to ^8.2.2

## 5.0.7

### Patch Changes

- [#125](https://github.com/dvashim/typescript-config/pull/125) [`2a2ba38`](https://github.com/dvashim/typescript-config/commit/2a2ba38573210a054d5a1ffd7799f19e8c809f74) - Document the `import.meta` typing gap in the base and library presets
  
  - **Docs:** Add a Troubleshooting entry for `TS2339: Property 'url' does not exist on type 'ImportMeta'`, covering the affected presets and how to resolve it
  - **Docs:** Note the same limitation in the library preset and preset-composition sections
  - **Docs:** Expand Contributing with the individual `check:*` scripts and how to check one preset

## 5.0.6

### Patch Changes

- [#123](https://github.com/dvashim/typescript-config/pull/123) [`d069fd9`](https://github.com/dvashim/typescript-config/commit/d069fd9c35f2e4efc1fcdafb90147ffd35d81364) - Update dev dependencies (Biome, Biome config, Changesets, publint) and bump pnpm to 11.22.0

## 5.0.5

### Patch Changes

- [#121](https://github.com/dvashim/typescript-config/pull/121) [`eb1c614`](https://github.com/dvashim/typescript-config/commit/eb1c6142d7e4c8feb290362130f0cdc1bab58223) - Upgrade release tooling to Changesets v3 and harden the CI workflows
  
  - **Tooling:** Move to Changesets v3 (`@changesets/cli` ^3.0.0, `@changesets/changelog-github` ^1.0.0). Replace the removed `prettier` config option with `format: false` — Biome does not format Markdown, so changelogs stay unformatted rather than pulling in a second formatter — and drop config keys that only restated defaults
  - **CI:** Rebuild the release workflow on the `changesets/action` v2 sub-actions (`select-mode` → `version`, or `pack` → `publish`), which the v3 CLI requires. Splitting the jobs scopes `id-token: write` to the publish step alone
  - **CI:** Start the release workflow from `permissions: {}` and grant each job only what it needs, set `persist-credentials: false` on every checkout, and skip the dependency cache in the release workflow so a privileged job cannot restore a cache written by a lower-privileged one
  - **CI:** Run the check workflow on pushes to `main` as well as pull requests, so the CI badge reflects a workflow that actually validates the default branch
  - **CI:** Correct a stale `actions/setup-node` version comment (the pinned SHA is v7.0.0, not v6) and group Dependabot's GitHub Actions updates into a single weekly pull request
  - **Docs:** Point the CI badge at `check.yml` instead of the release workflow
  - **Deps:** Bump dev dependencies (biome, changesets, `@types/node`) and pnpm to 11.21.0

## 5.0.4

### Patch Changes

- [#117](https://github.com/dvashim/typescript-config/pull/117) [`5a6209e`](https://github.com/dvashim/typescript-config/commit/5a6209e1ebcdc6f149ee0c486def19edfd7ae6cb) - Update dev dependencies (Biome, Biome config, publint) and bump pnpm to 11.20.0

## 5.0.3

### Patch Changes

- [#115](https://github.com/dvashim/typescript-config/pull/115) [`7dd76ef`](https://github.com/dvashim/typescript-config/commit/7dd76efca7aa4955566adee6ce54e392b62ba980) - Update repository tooling and CI

  - **Deps:** Update dev dependencies and bump pnpm to 11.18.0
  - **CI:** Resolve the release workflow's Node version from `.node-version` instead of an exact pin
  - **Repo:** Add `.gitattributes` to force LF checkouts and mark the commented tsconfig presets as jsonc

## 5.0.2

### Patch Changes

- [#110](https://github.com/dvashim/typescript-config/pull/110) [`c868e5c`](https://github.com/dvashim/typescript-config/commit/c868e5c5fa4360dd760023d3dd51f6ed3e591e5d) - Improve README navigation and links, and update dev dependencies

  - **Docs:** Expand the table of contents to list every subsection under Requirements, Presets, Usage, and Options
  - **Docs:** Link `SECURITY.md` and `CHANGELOG.md` by absolute URL so they resolve outside GitHub — neither file ships in the published package
  - **Docs:** Add a `tsc --showConfig` tip for inspecting the resolved config, move the badge link definitions to the bottom of the file, and describe `pnpm run check` in terms of the renamed `check:publint` script
  - **Deps:** Bump `@biomejs/biome` to ^2.5.5, `@dvashim/biome-config` to ^1.10.3, and `publint` to ^0.3.22

## 5.0.1

### Patch Changes

- [#107](https://github.com/dvashim/typescript-config/pull/107) [`4fb290e`](https://github.com/dvashim/typescript-config/commit/4fb290eac3d574fdb95217dc9206424e4d55f07b) - Internal tooling and dependency maintenance

  - **Tooling:** Replace `validate-package-exports` with `publint` for package exports validation
  - **Meta:** Normalize `repository.url` to the `git+https://` form
  - **Deps:** Bump dev dependencies (biome, changesets, biome-config, vite)

## 5.0.0

### Major Changes

- [#100](https://github.com/dvashim/typescript-config/pull/100) [`64d96e0`](https://github.com/dvashim/typescript-config/commit/64d96e01822ff725e0293b20c387f92d52776e3b) - Require TypeScript >= 7 (`peerDependencies` is now `>=7.0.0`). Consumers who need to stay on TypeScript 6 should remain on the 4.x line.

  Preset behavior is unchanged on TypeScript 7: type-check results and emitted output were verified identical between TypeScript 6.0.3 and 7.0.2. CI now also tests the latest TypeScript release in the peer range and runs real-emit smoke tests for `lib-dev`/`lib-prod`.

  - `tsconfig.base.json` no longer sets `types: []` — it is the TypeScript 7 default, so ambient `@types/*` auto-discovery stays blocked with no behavior change.
  - Upgrade note: TypeScript 7 rejects an `outDir` whose `rootDir` is left implicit when sources sit in a subdirectory (`error TS5011`). This can surface when emitting with the base preset; the library presets are unaffected (`composite` supplies a `rootDir`). See the README's Troubleshooting section.

### Patch Changes

- [#100](https://github.com/dvashim/typescript-config/pull/100) [`b0d0eeb`](https://github.com/dvashim/typescript-config/commit/b0d0eeb02552c51f988ae32517c8d06f92c8123d) - Remove redundant `isolatedModules` from `tsconfig.base.json` — it is implied by `verbatimModuleSyntax`, which the base config enables, so behavior is unchanged. Only configs that override `verbatimModuleSyntax: false` are affected: they no longer inherit `isolatedModules` and should set it themselves if still wanted.

## 4.0.7

### Patch Changes

- [#97](https://github.com/dvashim/typescript-config/pull/97) [`a07d550`](https://github.com/dvashim/typescript-config/commit/a07d550b888b07d64838810b3bb43ebd5b54de72) - Update development dependencies and pin the release CI to a known-good Node version

  - **Deps:** Bump `@biomejs/biome` to ^2.5.1, `@types/node` to ^26.0.1, `validate-package-exports` to ^1.1.0, and `vite` to ^8.1.0
  - **CI:** Pin the Release job to Node 24.16.0 to avoid the Node 24.17.0 undici regression that breaks `changeset version`

## 4.0.6

### Patch Changes

- [#91](https://github.com/dvashim/typescript-config/pull/91) [`8acf31f`](https://github.com/dvashim/typescript-config/commit/8acf31fd4944839247531d850fb75d4c2da16a60) - Overhaul README for accuracy and onboarding

  - Document required companion packages per preset (`@types/node` for `node`, `vite` for `app-react-vite`, React types for `app-react*`) and add a Troubleshooting section with verified error messages
  - Add a Quick start, a prose preset picker (replacing the invalid duplicate-`extends` block), a Compatibility table, and a "Combining presets in one project" example
  - Show the `lib-dev`/`lib-prod` dev–prod pairing as a two-file workflow with `tsc -b` invocations
  - Correct the copyright holder to Aleksei Reznichenko in `LICENSE` and the README, point the CI badge at `release.yml` (runs on `main`), and remove the stale `--experimental-strip-types` reference

## 4.0.5

### Patch Changes

- [#89](https://github.com/dvashim/typescript-config/pull/89) [`7265a59`](https://github.com/dvashim/typescript-config/commit/7265a59c6c998ea19e6f313b5e3881cdc7d8ab4e) - Update dev dependencies and bump pnpm to 11.6.0

## 4.0.4

### Patch Changes

- [#83](https://github.com/dvashim/typescript-config/pull/83) [`01a4e0a`](https://github.com/dvashim/typescript-config/commit/01a4e0af8a33715d1eb257e4b8bc692e6a83ba49) - Improve README and update internal tooling

  - **Docs:** Add a rationale ("Why") section and a "which config?" decision guide, document the TypeScript peer dependency in the install steps, make the `lib-dev`/`lib-prod` examples build-ready with `outDir`/`rootDir`, and correct the Node config description
  - **Tooling:** Bump devDependencies and the pnpm `packageManager` pin

## 4.0.3

### Patch Changes

- [#78](https://github.com/dvashim/typescript-config/pull/78) [`a993858`](https://github.com/dvashim/typescript-config/commit/a9938582471b7cbf2486ad247ae7f752c05414e4) - Internal maintenance — no consumer-facing changes.

  - Bump devDependencies (biome, changelog-github, biome-config, types/node, validate-package-exports, vite)
  - Bump pnpm packageManager to 11.0.9
  - Disable contributor thanks in GitHub changelog generation

## 4.0.2

### Patch Changes

- [#73](https://github.com/dvashim/typescript-config/pull/73) [`b400bd1`](https://github.com/dvashim/typescript-config/commit/b400bd111ec1750aaff3ee92989a72f4effe3800) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Upgrade development tooling: pnpm to 11.0.4 and @biomejs/biome to 2.4.14.

## 4.0.1

### Patch Changes

- [#67](https://github.com/dvashim/typescript-config/pull/67) [`9ada1a5`](https://github.com/dvashim/typescript-config/commit/9ada1a5efc2524bcf12bb6042c9927a3f04e654c) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Bump dev dependencies (@biomejs/biome, @dvashim/biome-config, vite)

## 4.0.0

### Major Changes

- [#65](https://github.com/dvashim/typescript-config/pull/65) [`0053433`](https://github.com/dvashim/typescript-config/commit/00534335e72ba67df68c60cf284a541d2c69a9ca) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Align module settings with TypeScript 6 defaults, and enable `.ts` import rewriting in `lib-dev`.

  - `tsconfig.base.json`: remove explicit `module: "es2022"`. TypeScript 6 now applies `module: "esnext"` by default, so library emit shifts from ES2022 to ESNext module syntax.
  - `tsconfig.node.json` and `tsconfig.app-react.json`: drop now-redundant `module: "esnext"` overrides (inherited from the TS 6 default).
  - `tsconfig.lib-dev.json`: add `allowImportingTsExtensions: true` and `rewriteRelativeImportExtensions: true` so library sources can use `.ts`/`.tsx` import specifiers that are rewritten to `.js`/`.jsx` on emit (TypeScript 5.7+).

## 3.1.3

### Patch Changes

- [#61](https://github.com/dvashim/typescript-config/pull/61) [`a8c0253`](https://github.com/dvashim/typescript-config/commit/a8c0253087c532b6933534fc961a3af03d3e0b2a) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Bump devDependencies

## 3.1.2

### Patch Changes

- [#58](https://github.com/dvashim/typescript-config/pull/58) [`bc8b993`](https://github.com/dvashim/typescript-config/commit/bc8b9937a4867f5d6c964404cde8aebd9a1674cb) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Improve documentation and update dependencies

  - **Docs:** Restructure README with a table of contents, dedicated Requirements section, Contributing section, License section, and rename Use to Usage
  - **Deps:** Bump devDependencies (@biomejs/biome 2.4.10 → 2.4.11, @dvashim/biome-config 1.5.12 → 1.5.13, @types/node 25.5.2 → 25.6.0, vite 8.0.7 → 8.0.8)

## 3.1.1

### Patch Changes

- [#55](https://github.com/dvashim/typescript-config/pull/55) [`6047cae`](https://github.com/dvashim/typescript-config/commit/6047caed13b6fd0a22b31a25af85485b1b668d96) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Update documentation to reflect ES2025 target and lib values

## 3.1.0

### Minor Changes

- [#53](https://github.com/dvashim/typescript-config/pull/53) [`8d72858`](https://github.com/dvashim/typescript-config/commit/8d72858221b1ee91f34a35aa564ce4cc32b5d404) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Bump target/lib from ES2024 to ES2025 and remove redundant `types: []` from lib-dev and app-react configs

  - **Configs:** Update `target` and `lib` to ES2025 in base and app-react configs
  - **Cleanup:** Remove redundant `types: []` from lib-dev and app-react (inherited from base)
  - **Deps:** Update `@dvashim/biome-config` and `vite` dev dependencies

## 3.0.1

### Patch Changes

- [#51](https://github.com/dvashim/typescript-config/pull/51) [`6e8fb2d`](https://github.com/dvashim/typescript-config/commit/6e8fb2d8cdb55149eeafefcdd31b18c162a89ac6) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Remove flat-square style override from README badges to use default rendering

## 3.0.0

### Major Changes

- [#49](https://github.com/dvashim/typescript-config/pull/49) [`34b6769`](https://github.com/dvashim/typescript-config/commit/34b6769d87afb2002ec8e48736f0fbcc2354eb32) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Remove duplicate and alias package exports, rewrite README

  - **Breaking:** Remove folder-style (`./lib/dev`, `./app/react/vite`) and short alias (`./base`, `./lib`, `./app`) exports — use dash-separated paths (`./lib-dev`, `./app-react-vite`) instead
  - **Docs:** Add package description, convert option lists to tables, add Socket.dev badge
  - **Build:** Bump `@dvashim/biome-config` and `@types/node`, simplify `biome.json`

## 2.0.5

### Patch Changes

- [#45](https://github.com/dvashim/typescript-config/pull/45) [`62f999d`](https://github.com/dvashim/typescript-config/commit/62f999ded6e545036f9ac1d90a2083976d49218b) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Update dev dependencies: `@biomejs/biome` to ^2.4.10 and `@dvashim/biome-config` to ^1.5.9

## 2.0.4

### Patch Changes

- [#43](https://github.com/dvashim/typescript-config/pull/43) [`4b4bf09`](https://github.com/dvashim/typescript-config/commit/4b4bf099e3d42c687ae630bdc7c6c57ab33dd348) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Fix release workflow skip condition that prevented npm publishing on changeset version PR merge

## 2.0.3

### Patch Changes

- [#41](https://github.com/dvashim/typescript-config/pull/41) [`e65964b`](https://github.com/dvashim/typescript-config/commit/e65964b9c8d370852e22bed25d665c9e062e1b93) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Update README badges and bump biome-config

  - **Docs:** Refactor README badges to reference-style links and add CI, license, and TypeScript badges
  - **Build:** Bump @dvashim/biome-config to ^1.5.6

## 2.0.2

### Patch Changes

- [#38](https://github.com/dvashim/typescript-config/pull/38) [`16f317e`](https://github.com/dvashim/typescript-config/commit/16f317e98eaec814f65a94564fe5e8ea8b42b386) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Add short aliases to configurations table in README

## 2.0.1

### Patch Changes

- [#35](https://github.com/dvashim/typescript-config/pull/35) [`e2fea03`](https://github.com/dvashim/typescript-config/commit/e2fea0340bb72b5dcb997ced48a94ab9914c0c55) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Bump devDependencies and update CI workflows

  - **@biomejs/biome:** ^2.4.8 → ^2.4.9
  - **@dvashim/biome-config:** ^1.4.0 → ^1.5.1
  - **validate-package-exports:** ^0.22.0 → ^0.23.0
  - **vite:** ^8.0.2 → ^8.0.3
  - **CI:** Bump pnpm/action-setup to v5 for Node 24 compatibility
  - **CI:** Run checks on push to non-main branches instead of main

## 2.0.0

### Major Changes

- [#33](https://github.com/dvashim/typescript-config/pull/33) [`5b779ff`](https://github.com/dvashim/typescript-config/commit/5b779ff6805b8de98b10990cb86f5608a6759d08) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Upgrade to TypeScript 6

  - **Breaking:** Require TypeScript >= 6 (added as peerDependency); configs now rely on TS 6 defaults for `strict`, `moduleResolution`, `noUncheckedSideEffectImports`, `forceConsistentCasingInFileNames`, and `useDefineForClassFields`
  - **Configs:** Bump base target/lib from es2022 to es2024
  - **Configs:** Add `isolatedDeclarations` to lib-dev
  - **Configs:** Add `DOM.AsyncIterable` to app-react lib
  - **Configs:** Add explicit `types: []` to lib-dev and app-react
  - **Configs:** Remove redundant `inlineSources` from lib-prod and `removeComments` from lib-dev
  - **Configs:** Node config now inherits target/lib from base
  - **Build:** Upgrade to Node 24, TypeScript 6, Vite 8, Biome 2.4.8
  - **Tests:** Enrich test file to exercise strict options; clean up test configs
  - **Docs:** Update CLAUDE.md and README to reflect all changes

## 1.1.12

### Patch Changes

- [#31](https://github.com/dvashim/typescript-config/pull/31) [`e641ab6`](https://github.com/dvashim/typescript-config/commit/e641ab61098624460b6403472bb77f15e2c31b8f) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Reorganize all config files and README by official TSConfig reference categories

  - **Base config:** Reorganize options by official categories (Type Checking, Modules, Emit, JavaScript Support, Interop Constraints, Language and Environment, Completeness), add `types: []` to prevent auto-inclusion of `@types/*` packages, add `isolatedModules: true` for safe isolated transpilation
  - **Extending configs:** Align category comments with official TSConfig categories (Modules, Emit, Language and Environment, Projects)
  - **README:** Update Rules section to match new category structure, document `types` and `isolatedModules` options

## 1.1.11

### Patch Changes

- [#29](https://github.com/dvashim/typescript-config/pull/29) [`aa9e48d`](https://github.com/dvashim/typescript-config/commit/aa9e48d26bddf09859b24bda5f32702692ff078a) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Audit and improve TypeScript configs, tests, CI, and documentation

  - **Configs:** Fix `allowUnreachableCode` polarity to `false`, remove deprecated `importsNotUsedAsValues`, add JSONC category comments to all dist configs
  - **Tests:** Remove `lib` overrides from test configs so they validate actual config values, add `globals.d.ts` for non-DOM configs
  - **CI:** Use `.node-version` file instead of inline `lts/*` in workflows
  - **Docs:** Expand README Rules section to cover all 6 configs, improve Use section descriptions, update Configurations table with both nested and flat export paths
  - **Tooling:** Update `.gitignore` to ignore all `.tsbuildinfo` files, add `@types/node` and `vite` devDependencies

## 1.1.10

### Patch Changes

- [#27](https://github.com/dvashim/typescript-config/pull/27) [`8f32639`](https://github.com/dvashim/typescript-config/commit/8f326398ae4c80019859d0284b5ec99d70b25755) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Improve CI/CD workflows and fix internal tooling

  - **CI:** Add explicit permissions to check and release workflows
  - **CI:** Prevent release workflow from re-triggering on bot commits
  - **CI:** Run checks before publishing in release workflow
  - **Fix:** Improve `check:ts` script to properly exit on TypeScript errors
  - **Config:** Change changeset access level from restricted to public
  - **Deps:** Update devDependencies (biome, changesets, biome-config, validate-package-exports)

## 1.1.9

### Patch Changes

- [#25](https://github.com/dvashim/typescript-config/pull/25) [`3e2aa2c`](https://github.com/dvashim/typescript-config/commit/3e2aa2c7d685f34c826a4f840f2ccdbdc31457a4) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Update dependencies to the latest

## 1.1.8

### Patch Changes

- [#23](https://github.com/dvashim/typescript-config/pull/23) [`3bac91e`](https://github.com/dvashim/typescript-config/commit/3bac91e48cf42c3887adf43a2409ea42ed8f1402) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Test configs with typescript

## 1.1.7

### Patch Changes

- [#21](https://github.com/dvashim/typescript-config/pull/21) [`178f8c2`](https://github.com/dvashim/typescript-config/commit/178f8c202dd129da51184cad29f51eed60c9b628) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Minor updates

## 1.1.6

### Patch Changes

- [#18](https://github.com/dvashim/typescript-config/pull/18) [`9ecb923`](https://github.com/dvashim/typescript-config/commit/9ecb923c22cb7b961421d72429cae31c47d2d7b5) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Readme minor fixes

## 1.1.5

### Patch Changes

- [#16](https://github.com/dvashim/typescript-config/pull/16) [`4da7a61`](https://github.com/dvashim/typescript-config/commit/4da7a610e691bc4c4b393d8d6feccb3e7401e616) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Update Biome and configs

## 1.1.4

### Patch Changes

- [#14](https://github.com/dvashim/typescript-config/pull/14) [`10e7fa3`](https://github.com/dvashim/typescript-config/commit/10e7fa37382148361fee9638eb5f81ccc84e91db) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Add descriptions to readme

## 1.1.3

### Patch Changes

- [#12](https://github.com/dvashim/typescript-config/pull/12) [`3ce0afb`](https://github.com/dvashim/typescript-config/commit/3ce0afb65a690f5272dd41c55beaeabc38a82bdf) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Fix badge label

## 1.1.2

### Patch Changes

- [#10](https://github.com/dvashim/typescript-config/pull/10) [`7ac1c3b`](https://github.com/dvashim/typescript-config/commit/7ac1c3bb4fee24569b29d207a8f9410feb5a7819) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Improve readme

## 1.1.1

### Patch Changes

- [#8](https://github.com/dvashim/typescript-config/pull/8) [`06352c0`](https://github.com/dvashim/typescript-config/commit/06352c004c1c6d92b94a5b11a0a962da3bd6bf3d) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Add README badges

## 1.1.0

### Minor Changes

- [#6](https://github.com/dvashim/typescript-config/pull/6) [`f0da2aa`](https://github.com/dvashim/typescript-config/commit/f0da2aa09ce9979b24d9ae75bf232ecc93b09996) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Update configs, add app/node for vite/react projects, improve README

## 1.0.3

### Patch Changes

- [`c53f5e7`](https://github.com/dvashim/typescript-config/commit/c53f5e72a0c76f019dbb922cdb07a53e17571cb4) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Testing release

## 1.0.2

### Patch Changes

- [#3](https://github.com/dvashim/typescript-config/pull/3) [`5821908`](https://github.com/dvashim/typescript-config/commit/58219087547249568c135cbf22fd08d4580317eb) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Update Readme (2)

## 1.0.1

### Patch Changes

- [#1](https://github.com/dvashim/typescript-config/pull/1) [`63c4c43`](https://github.com/dvashim/typescript-config/commit/63c4c4365a1cd4437fed49fb885145777fa42978) Thanks [@aleksei-reznichenko](https://github.com/aleksei-reznichenko)! - Update Readme
