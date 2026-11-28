# The Taxicab Number Game

[![CI](https://github.com/cariocaphil/taxicab-number-game/actions/workflows/ci.yml/badge.svg)](https://github.com/cariocaphil/taxicab-number-game/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/cariocaphil/taxicab-number-game/graph/badge.svg)](https://codecov.io/gh/cariocaphil/taxicab-number-game)

**Live Demo:** [https://taxicab-number-game.vercel.app/](https://taxicab-number-game.vercel.app/)

An interactive educational mathematics game inspired by the famous Hardy–Ramanujan number **1729** and the broader sequence of numbers that share its remarkable property.

> **Note:** The Codecov badge becomes meaningful after Codecov is connected to this repository and at least one coverage upload has succeeded (see [Continuous integration](#continuous-integration) below).

## Motivation

Taxicab numbers make abstract number theory tangible. By framing discovery around illustrated taxi number plates, the project aims to help learners notice patterns, form conjectures, and connect stories from mathematical history with hands-on exploration.

## The Hardy–Ramanujan story

In 1918, G. H. Hardy visited Srinivasa Ramanujan in hospital and remarked that the taxi he had taken bore the rather dull number 1729. Ramanujan replied at once that 1729 is actually remarkable: it is the smallest positive integer that can be expressed as the sum of two positive cubes in two different ways. That anecdote is the spark for this game.

## Mathematical foundation

The game explores numbers from **OEIS [A001235](https://oeis.org/A001235)**: positive integers that can be written as the sum of two positive integer cubes in **at least two** distinct ways. Classic examples include 1729, 4104, 13832, and many larger values.

This is broader than the strict **Taxicab / Ta(n)** sequence, which identifies only the *smallest* positive integer with *n* distinct representations. **1729** is Ta(2). Later catalogue entries also have two representations, but they are larger educational examples from A001235 — not further Ta(n) terms.

The project keeps the name *Taxicab Number Game* while using mathematically accurate explanations in the UI and documentation.

## Two-phase game experience

### Phase 1 — Spot the taxicab number

Players see six selectable taxis with mixed **four-, five-, and six-digit** license plates (exactly two of each length). Exactly one plate is an A001235 number from the curated catalogue. Incorrect picks give accessible feedback; a correct pick locks the fleet and offers **Continue**.

### Phase 2 — Reveal the representations

Continue unlocks the progressive reveal experience: the discovered number appears on a taxi plate with two hidden cube-sum equations. Players reveal each representation from domain data. After completion they can start a **New round** with a fresh target and distractors.

Surrounding chrome (such as the header brand) does not reveal the current target.

### Interactive 3D cube visualization

When a representation is revealed, the game shows an interactive 3D visualization of its two cubes as surface-segmented solids with mathematically accurate relative proportions. The goal is educational: players can see that two different combinations of cube volumes produce the same total (for example `1³ + 12³ = 1729` and `9³ + 10³ = 1729`).

- Dimension and volume labels, plus a short explanation, are always shown as text so the mathematics is understandable without using the 3D scene.
- For large catalogue edges the surface grid is simplified; the UI states clearly that the grid no longer marks every unit cube while proportions and numeric labels remain exact.
- **Explore 3D** is an explicit opt-in: OrbitControls stay off by default so mobile page scrolling is not blocked. After exploring, **Done exploring** restores normal scrolling. **Reset camera** restores the initial isometric framing.
- Three.js is lazy-loaded only when a visualization mounts, so the selection phase does not pay the WebGL bundle cost up front.
- At most one interactive WebGL canvas is mounted at a time: earlier revealed representations keep their math labels and switch to a quiet static diagram while the latest revealed representation owns the live 3D view.
- If WebGL is unavailable, initialization fails, the lazy chunk fails, or the context is lost, a static diagram substitute is shown. Math labels are not duplicated into that fallback.
- When the 3D path falls back, **Explore 3D** and **Reset camera** are hidden; captions and equations remain.
- With `prefers-reduced-motion: reduce`, orbit damping is disabled for snappier camera interaction.

## Mathematical domain

The pure TypeScript domain lives in `src/domain/taxicab/` and has **no React dependency**.

### Domain model

- `CubePair` — `{ a, b }` with the normalization invariant `1 ≤ a ≤ b`
- `TaxicabPuzzle` — `{ id, target, representations }` with no gameplay state
- `TaxicabRound` — `{ puzzle, candidates }` for a selection round

### Engine

- `cube`, `sumOfCubes`, `findCubePairs` — public `number` API with **BigInt** arithmetic internally
- `validatePuzzle` — structural checks plus set-equality against `findCubePairs`
- `generateTaxicabRound` — mixed-digit round generation with injectable randomness

### Puzzle catalogue

`TAXICAB_PUZZLES` is a local, deterministic curated subset of A001235 (≥12 puzzles) covering four-, five-, and six-digit targets. Each catalogue entry has **exactly two** representations, verified against `findCubePairs`. Existing IDs such as `1729` remain stable. There is **no** runtime OEIS fetch. The largest representation edge is `CATALOGUE_MAX_EDGE` (currently **53**), derived from `TAXICAB_PUZZLES` in `src/domain/taxicab/puzzles.ts`.

### Round generation strategy

Each round:

1. Picks a catalogue puzzle at random (avoiding an immediate repeat of the previous target when alternatives exist).
2. Builds digit quotas `{4:2, 5:2, 6:2}`, consuming one slot for the target’s length.
3. Fills remaining slots with **distractors** of the required length.

Distractors are **not** assumed incorrect merely because they are absent from the catalogue. Each candidate is checked with `findCubePairs` and accepted only when it has fewer than two distinct positive cube-pair representations.

Generation uses **bounded random sampling** (128 attempts) then a **capped sequential fallback** (256 probes) so rounds always terminate — including under pathological deterministic RNG. Candidate order is shuffled with Fisher–Yates.

## Technology stack

- React 19
- TypeScript (strict mode)
- Vite
- pnpm
- Oxlint
- Vitest (with `@vitest/coverage-v8`)
- React Testing Library
- GitHub Actions CI
- Codecov (coverage uploads from CI)
- Vercel (preview and production continuous delivery)
- Plain CSS with CSS custom properties
- Three.js with React Three Fiber and Drei (lazy-loaded 3D visualization)
- i18next with react-i18next (English-only internationalization foundation)

## 3D rendering architecture

Visualization components live under `src/components/visualization/`:

- Pure helpers in `cubeLayout.ts` / `surfaceGrid.ts` compute placement, camera framing, and surface-grid density without WebGL. Edges ≤ 16 use a full unit surface grid; larger edges use up to 12 segments.
- `cubeTheme.ts` holds shared `CUBE_VARIANT_THEME` for WebGL materials, caption CSS variables, and the static fallback SVG.
- `webglSupport.ts` exposes `isWebGLAvailable()` (mockable in tests); the capability probe is cached at module scope so repeated mounts do not allocate throwaway contexts.
- `UnitCubeBlock` renders one solid cube with a surface grid (not `n³` voxel meshes).
- `CubeScene.tsx` owns lights, blocks, isometric framing, `resetToken` camera reset, and ExploreControls only while exploring.
- `CubePairVisualization` (named export only) hosts a demand-framed R3F `Canvas`. The parent `lazy()` remaps the named export to `default` for code-splitting. CSS uses `width`/`height: 100% !important` on the canvas so it fills the aspect-ratio host despite R3F’s inline pixel sizing; revisit that override when upgrading `@react-three/fiber`.
- `CubeVisualizationFallback.tsx` is the static SVG substitute (no duplicate math labels). It shows a default WebGL-unavailable message; that message is omitted for quiet demotion when another representation owns the live canvas. Hatch pattern ids are document-unique via `useId()`.
- `CubeVisualizationCaption.tsx` owns educational dimension/volume copy and the simplified-grid disclaimer.
- `SceneErrorBoundary.tsx` only notifies the parent on render/lazy failures — it does not render the fallback itself.
- Parent `CubeVisualization` is the composition root: it gates WebGL vs fallback via `enableWebGL` / failure state, owns Explore / Reset controls, and renders the fallback UI. Canvas init errors and `webglcontextlost` likewise switch the parent to the static fallback.
- Progressive revelation still uses only `revealedCount` from `useTaxicabGame`; visualizations appear iff a representation slot receives a non-null `CubePair`. `enableWebGL` is true only for the most recently revealed slot so two canvases never run concurrently.

**WebGL:** Required for the interactive scene. Without it, or after failure/context loss, the game remains fully playable with equations, labels, and the static diagram fallback.

## Internationalization

Player-facing copy is externalized through **i18next** / **react-i18next**. English is the only supported language today; the setup prepares the app for future locales without changing appearance or gameplay.

- Resources live under `src/i18n/`: `locales/en.json` (single default namespace), `index.ts` (init), and `i18next.d.ts` (type-safe keys derived from the English resource).
- Init runs once from `src/main.tsx` (and Vitest setup) with `lng` / `fallbackLng` / `supportedLngs: ['en']` and `interpolation.escapeValue: false`.
- Components resolve strings with `useTranslation()` at the presentation boundary. Dynamic values use interpolation; volume/unit copy uses i18next pluralization.
- Accessibility labels, live-region announcements, visualization controls, captions, and fallback messages are included. The document `lang` attribute remains `en`; title and meta description sync from the English resource after init.
- The mathematical domain in `src/domain/taxicab/` stays independent of i18n. Visible math notation (equations, dimensions, plate numbers) and developer-facing domain errors are not translated.

## Getting started

### Prerequisites

- Node.js (compatible with the Vite toolchain)
- [pnpm](https://pnpm.io/) (this project pins `packageManager` to `pnpm@12.23.0`)

### Installation

```bash
pnpm install
```

### Development

```bash
pnpm dev
```

### Quality checks

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm test:coverage
pnpm test:watch
```

- `pnpm lint` — Oxlint
- `pnpm typecheck` — TypeScript project references (`tsc -b`)
- `pnpm test` — Vitest once (no watch)
- `pnpm test:coverage` — Vitest once with V8 coverage (`text`, `html`, and `lcov` reporters)
- `pnpm test:watch` — Vitest in watch mode for local development

After `pnpm test:coverage`, open `coverage/index.html` in a browser to inspect the HTML report. The `coverage/` directory is gitignored.

Domain unit tests run under Vitest’s node environment and do not require a browser; they stay free of visualization imports. Visualization layout math is tested without a real WebGL context; Canvas rendering is mocked at the module boundary. Shared helpers in `cubeVisualizationAssertions.ts` cover math-label and fallback assertions across the visualization suites. Vitest boots the English i18n resource in `src/test/setup.ts` so component tests assert real English copy rather than mocked translation keys.

### Production build

```bash
pnpm build
```

Preview the production build with:

```bash
pnpm preview
```

## Continuous integration

Every pull request targeting `main`, every push to `main`, and manual `workflow_dispatch` runs trigger `.github/workflows/ci.yml` on `ubuntu-latest`. The single CI job:

1. Installs dependencies with `pnpm install --frozen-lockfile`
2. Runs Oxlint (`pnpm lint`)
3. Runs TypeScript checking (`pnpm typecheck`)
4. Runs Vitest with coverage (`pnpm test:coverage`)
5. Builds the production app (`pnpm build`)
6. Uploads `coverage/lcov.info` to Codecov

Coverage thresholds are not enforced in Vitest yet. Codecov status checks are configured as informational in `codecov.yml` so coverage reporting does not act as a hard merge gate on its own.

### Codecov setup (manual)

This repository is public. Codecov still typically needs a repository upload token for uploads to protected branches such as `main`.

1. Sign in at [codecov.io](https://codecov.io) with GitHub and add `cariocaphil/taxicab-number-game`.
2. Copy the repository upload token from Codecov.
3. In GitHub → **Settings → Secrets and variables → Actions**, create a repository secret named `CODECOV_TOKEN` with that value.
4. Re-run the CI workflow (or merge a PR) and confirm the Codecov upload step succeeds in the job log.
5. Confirm the coverage badge and Codecov project page show data after the first successful upload.

Pull requests from forks do not receive repository secrets. The Codecov action falls back to tokenless upload for fork PRs when Codecov allows it; upload problems are logged but do not fail the CI job (`fail_ci_if_error: false`).

Do not commit tokens or other secrets.

### Requiring CI before merge

To block merges until CI is green, configure either branch protection or a repository ruleset on `main`:

1. GitHub → **Settings → Rules → Rulesets** (or **Branches → Branch protection rules**).
2. Target `main`.
3. Enable **Require status checks to pass**.
4. Add the CI job check (workflow name **CI**, job **Lint, typecheck, test, and build**).
5. Optionally require a pull request before merging and disallow bypass for administrators as appropriate.

Require the GitHub Actions CI check for merge gating. Treat Codecov as informational until you intentionally tighten coverage policy.

## Deployment

Hosting and continuous delivery use **Vercel’s native GitHub integration**. GitHub Actions continues to own CI (lint, typecheck, test, build, Codecov); Vercel owns preview and production deploys. This repository does not ship Vercel CLI scripts, deploy tokens, or custom deploy workflows.

- **Pull requests** targeting `main` receive a Vercel **preview** deployment.
- **Merges to `main`** trigger a Vercel **production** deployment.
- **Production URL:** [https://taxicab-number-game.vercel.app/](https://taxicab-number-game.vercel.app/)

`pnpm build` produces a static site in `dist/` (Vite’s default output). Vercel’s automatic Vite detection is preferred; there is no committed `vercel.json`.

### Vercel project settings

The GitHub repository is already connected in the Vercel dashboard. Confirm these settings if you re-import or audit the project:

- **Framework preset:** Vite
- **Install command:** Vercel’s default (detects pnpm from `packageManager` / `pnpm-lock.yaml`)
- **Build command:** `pnpm build`
- **Output directory:** `dist`
- **Production branch:** `main`

Pull requests receive preview deployment comments and status checks through the Vercel GitHub app. Do not commit Vercel tokens, `.vercel` local state, or other secrets.

## Project status

- **PR #1** — Project Foundation & Application Shell
- **PR #2** — Taxicab Number Domain Model & Mathematical Engine
- **PR #3** — Interactive Taxicab Number Game (progressive reveal)
- **PR #4** — Spot the Taxicab Number (A001235 selection + dynamic reveal)
- **PR #5** — Interactive 3D Cube Visualization
- **PR #6** — Internationalization Foundation (i18n)
- **PR #7** — Continuous Integration & Codecov
- **PR #8** — Continuous Delivery with Vercel

## Roadmap (provisional)

- **PR #1** — Project Foundation & Application Shell
- **PR #2** — Taxicab Number Domain Model
- **PR #3** — Interactive Taxicab Number Game (progressive reveal)
- **PR #4** — Spot the Taxicab Number (mixed-digit discovery + dynamic reveal)
- **PR #5** — Interactive 3D Cube Visualization
- **PR #6** — Internationalization Foundation (i18n)
- **PR #7** — Continuous Integration & Codecov
- **PR #8** — Continuous Delivery with Vercel

## License

Private project — rights reserved unless otherwise noted.
