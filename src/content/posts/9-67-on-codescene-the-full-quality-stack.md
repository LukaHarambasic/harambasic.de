---
title: "9.67 on CodeScene: The Full Quality Stack"
description: "I bet 3.4 out of 10. It scored 9.67. A full inventory of every static check, linter, test guard, ratchet, and agent hook that made it happen."
image: TODO
published: 2026-12-10
updated: 2026-12-10
tags:
  - Development
tldr: "TypeScript 7 with every strict flag, Biome + type-aware linting, dead code detection, duplicate detection, secret scanning, CI workflow auditing, custom pattern rules, per-file quality ratchets, mutation tests, and agent guardrails that run on every file an AI edits. CodeScene arrived after all of it was already there."
---

## The bet

Yesterday we ran CodeScene on an internal project for the first time. Before the results came in, I bet the team 3.4 out of 10.

It came back at 9.67.

The project had been running a stack of static checks from day one. The kind I drop into every new repo. I had never measured the quality score against anything until now, and CodeScene only arrived after the quality was already there.

This post is a full inventory of everything that produced that number.

---

## Orchestration

The first thing that prevents quality drift is not a linter. It is having one canonical list of checks that every surface runs from.

A single `quality.ts` script owns the full list and exposes named modes. Local git hooks, CI, and the merge queue all call the same script. There is no way for the CI pipeline to run a stricter or looser version than your laptop. The modes are roughly:

- **staged** (pre-commit): format, whitespace, workflows
- **push** (pre-push): text, workflows, strictness, risk tiers, doc references
- **affected**: runs only the checks relevant to which paths changed
- **pr**: Biome and type check over the whole repo, then the affected steps
- **full**: every static check, build, coverage, golden suites, canaries

The `affected` mode maps changed paths to checks. Change a migration file and Squawk runs. Change a source file and related unit tests run alongside Biome. Change a tsconfig and a full typecheck runs. This keeps the fast path fast without letting anything slip through.

---

## Type checking: TypeScript strict

TypeScript 7 runs `tsc --noEmit` over every `.ts` file. Vue projects get an additional `vue-tsc` pass. Every strict flag is on:

| Flag | What it forces |
|---|---|
| `strict` | The whole strict family. |
| `noUncheckedIndexedAccess` | `arr[i]` and `obj[key]` may be undefined. |
| `exactOptionalPropertyTypes` | `x?: T` does not accept an explicit undefined. |
| `noPropertyAccessFromIndexSignature` | Index-signature keys must use bracket notation. |
| `noImplicitOverride` | `override` is required. |
| `noImplicitReturns` | Every code path returns. |
| `noFallthroughCasesInSwitch` | No silent fallthrough. |
| `noUnusedLocals`, `noUnusedParameters` | No dead variables or parameters. |
| `allowUnreachableCode: false` | Unreachable code is an error. |
| `noUncheckedSideEffectImports` | Side-effect imports must resolve. |
| `erasableSyntaxOnly` | No enums, parameter properties, or namespaces. |
| `isolatedDeclarations` | Every export states its type. |
| `verbatimModuleSyntax` | Imports are not rewritten at emit. |

If it compiles, the types hold. That is the contract the rest of the stack builds on.

---

## Linting

### Biome

Biome handles formatting and static analysis in one pass. The `all` preset means every rule of every group is at error. Warnings are errors too (`--error-on-warnings`). Domains are switched on and off per project type: `project`, `test`, `types`, `vue` on; framework domains not in use off.

Size and complexity limits are enforced: `noExcessiveCognitiveComplexity`, `noExcessiveLinesPerFunction`, `noExcessiveLinesPerFile`, `useMaxParams`, `noNestedTernary`. Every new function has to stay within them. Older functions that predate the strict config carry a debt comment: split it when you next touch it.

License checking is on: every direct dependency needs a declared SPDX licence, and AGPL, GPL, LGPL, and SSPL are refused.

Custom GritQL plugins extend Biome for domain-specific constraints. Examples: no raw HTML element in component files, no route setting its own heading, no ad-hoc width values. These are rules a generic linter cannot know about.

Where Biome would overlap with more capable tools, Biome's version is switched off with a reason in config. Unused disable comments are errors.

### Type-aware linting

A second linter runs with TypeScript's own type checker, not Biome's inferred types. This catches runtime-class bugs that static analysis alone cannot see: unhandled promises, bad type assertions, import cycles, switch exhaustiveness gaps, strict boolean expressions.

Key rule groups enabled: `correctness`, `suspicious`, `pedantic`, `perf`, `nursery`. The `typescript` plugin adds `switch-exhaustiveness-check` (a union with no `default` is exhaustive), `strict-boolean-expressions` (only nullable objects), `promise-function-async`, `use-unknown-in-catch-callback-variable`. The `import` plugin adds cycle detection. The `promise` plugin enforces `catch-or-return` and `prefer-await-to-then`. Unused disable comments are errors here too.

The two linters cover different ground on purpose.

---

## Architecture and dead code

### Dependency architecture

Forbidden-import rules enforce the architecture as code. Examples: no circular imports, no library code importing UI, no server functions importing components, no production code depending on a devDependency, no imports of retired libraries. Known violations sit in a baseline file and can only shrink.

The import graph is also used to scope what needs to run. Golden test suites for invoicing and accounting follow the import graph of their entry points, so they only re-run when something they actually depend on changes.

### Dead code

knip finds unused files, exports, dependencies, re-exports, type-only imports, enum members, and duplicate exports. `includeEntryExports: true` means nothing gets a free pass for being in an entry file. If it is not used, it fails.

A second pass finds code that only tests reach. knip counts test files as users, so production-unreachable exports need a separate check against a ratcheted baseline.

---

## Duplication

jscpd runs over TypeScript, Vue, and CSS. Any clone above 50 tokens or 5 lines fails. The threshold is zero: no copy-paste. Clone counts are ratcheted per file pair and can only shrink. A canary proves that oversized files are not silently skipped.

---

## Security

### Secrets

secretlint scans every file git would commit for leaked credentials, using the recommended preset.

### CI/CD workflows

actionlint checks GitHub Actions syntax, expressions, and shell steps. zizmor runs `--offline --persona=pedantic` and catches template injection, credentials exposed in the checkout, excessive permissions, unpinned actions, and missing concurrency groups. CI also runs zizmor's online audits. Binaries are fetched and checksum-verified.

A workflow check enforces that every `uses:` is pinned to a commit SHA with a version comment. No floating tags.

---

## Custom pattern rules

Pattern rules catch drift that standard linters cannot see. Each is a per-file ratchet. Examples:

| Rule | Catches |
|---|---|
| `money-rounding` | Direct `Math.round(x*100)/100` instead of a shared `roundMoney` helper |
| `utc-calendar-day` | `toISOString().slice(0,10)` where a timezone-aware date is needed |
| `env-literal-fallback` | `process.env.X ?? "default"` patterns that bypass the env manifest |
| `rate-limit-rpc-outside-limiter` | Rate limit RPC calls that skip the shared `withRateLimit` wrapper |
| `select-all-columns-in-hook` | `select("*")` on large tables in data-fetching hooks |
| `await-in-route-loader` | Blocking `await` in route loaders (a performance rule) |
| `fixed-ports` | Hard-coded port numbers in test servers |
| `git-z` | `git` calls listing file names without `-z`, which breaks on non-ASCII paths |
| `skipped-tests` | `xit`, `xtest`, `xdescribe` in test files |
| `no-dashes` | Em or en dashes in code, workflows, JSON, or Markdown |

---

## Repository hygiene rules

A bespoke rule engine enforces structural constraints that linters cannot see. Some examples:

| Rule | Enforces |
|---|---|
| `package-scripts` | Scripts are `bun`, `node`, or a local binary. No inline shell operators. Every script file is a `.ts` file that exists. |
| `workflows` | Actions pinned to a SHA with a version comment. Top-level permissions declared. Timeout on every job. No `${{ }}` in `run:` steps. |
| `text-files` | UTF-8, no BOM, LF line endings, final newline. |
| `env-manifest` | Every env var the code reads and every secret a workflow uses is declared in a central manifest. Every declared one is used. |
| `manifests` | Private packages are ES modules. Exact dependency versions only. |
| `suppressions` | Every lint suppression has a reason. `@ts-ignore` and `@ts-nocheck` are banned. |
| `public-tests` | Every value exported from a tool's index is referenced by that tool's tests. |
| `instructions` | CLAUDE.md and rule files stay small, lines stay under 200 characters, every relative link resolves. |
| `retired-names` | A name an area retired is gone everywhere, backed by a rename codemod. |

---

## Tests

### Unit tests with a preload guard

Every test file shares four guards via a preload at run time:

1. A test with no assertion fails.
2. A `fetch` to any host other than loopback throws.
3. Spawning external CLIs like `npx` or `bunx` throws.
4. Under CI, a skipped test fails.

A test that passes without asserting anything is a passing lie. The first guard makes that impossible.

### Timezone run

The full test suite runs twice: once in the default timezone, once in Europe/Copenhagen. Local and UTC dates diverge there, so any test that encodes the wrong timezone assumption fails on the second run.

### Database tests

pgTAP files run against a fresh database built from the branch's migrations. Row level security is swept: every table has RLS enabled, there is an allowlist of functions authenticated roles may execute, and no plaintext token columns exist in the schema.

### Browser tests

Playwright specs run against the production build in two shards. `affected` mode maps changed areas to relevant specs so the full suite does not need to run on every PR. A production smoke run follows every deploy, with automatic rollback on failure.

### Coverage ratchet

Coverage is tracked per file against a baseline. A file may fall at most 2 percentage points below its baseline. New files need 80%. Per-workspace floors exist and can only go up. The score is a ratchet, not a suggestion.

### Mutation tests

Each mutation changes one line in a gate or refusal. A named test must go red. If it does not, the test was not checking what it claimed. This runs weekly in CI.

### AI evals

Every pipeline agent runs as it would in production, checked deterministically and by a judge model. Every Claude skill is evaluated with and without it, graded by regexes, tool-use checks, and rubrics. Results go to a dashboard. A check prevents an AI-related change from shipping without a corresponding eval.

---

## The ratchet system

A `quality-baseline.json` records per file:

- Lint suppression counts
- Untested public functions
- Missing eval cases
- Clone pairs from jscpd
- Line coverage

Every count can only go down. A new entry in the baseline fails lint until `--update-baseline` records it. A removed entry fails lint until the removal is recorded. This means every change to quality is visible in review. Regressions cannot sneak past.

The same ratchet principle applies to architecture violations, duplicate counts, known Biome rule hits, pattern rule counts, and bundle size. If a number improves, the baseline records the new lower number, and the slack is gone.

---

## Meta-checks: the checks that guard the checks

### Strictness guard

A strictness check runs in every gate and fails when a change weakens a check against the merge base. It catches new suppressions (`biome-ignore`, `@ts-expect-error`, `as any`, `.skip`, `.only`, `xit`), config loosening (Biome rules turned off, tsconfig flags disabled, knip rules removed, coverage thresholds lowered, baselines raised), and workflow sabotage (`--no-verify`, `|| true`, `continue-on-error`, deleted check steps).

You cannot quietly make the checks easier.

### Rule canaries

Each canary seeds a real mistake into a throwaway worktree and verifies the check catches it, with a control run on the unchanged tree confirming the check passes clean. Canaries cover architecture rules, Biome rules and plugins, bundle budgets, changelog requirements, duplicate detection, design system rules, pattern rules, strictness cases, and workflow checks. A new rule must ship with its canary.

### Risk tiers

Paths are grouped into tiers. Tier 0 is licence-critical and security-critical: invoicing, taxation, money, auth, rate limiting, CSP, billing, CI check scripts, and agent hooks. Tier 1 is application code. Tier 2 is surface: routes, components, content, docs.

A PR is capped by counted lines. Work that would exceed the cap is planned as a stack. CI derives the tier from the changed paths and labels the PR.

### Mandatory fresh review

A tier 0 change, or a change above a line count threshold, gets reviewed by an Opus session in a headless run with read-only tools and none of the author's context. Findings follow a schema: file, line, summary, failure, fix. A landing gate refuses `gh pr create` or merge until both the review and the full affected check have passed.

---

## Agent guardrails

This is the part that changes what AI-assisted development looks like in practice.

A set of hooks in `.claude/hooks/` runs at different points in the agent's work loop:

- **PostToolUse (`check-edited.ts`)**: runs the linters on every file the agent edits and returns the findings immediately. The agent sees the result before its next action.
- **PreToolUse (`instructions.ts`)**: loads the governing `CLAUDE.md` and type/test/workflow rules before a new file is written.
- **PostToolUse for Supabase**: rewrites any single-table SELECT into a read-only transaction with a 5-second timeout. Anything else needs approval.
- **Stop (`lesson-checkpoint.ts`)**: asks the agent to record a lesson after an error or correction.
- **Pre-land**: refuses `gh pr create` and merge until the affected stamp and a clean review both exist.

Lessons are recorded in `.claude/lessons/` with file globs and keywords. The harness injects matching lessons on session start, before each edit, and on stop. 50+ recorded lessons from past mistakes load automatically when the relevant paths are touched.

The quality gate runs whether a human or a model wrote the code.

---

## Scheduled sweeps

| When | What |
|---|---|
| Every PR | Type check and repo rules required. Full static and unit tests on dispatch. |
| Weekly | Full suite on main: every static check, full unit coverage, database, golden documents, e2e, canaries. Slack on failure. |
| Weekly | Performance benchmark against a production build, compared with a baseline. Slack on regression. |
| Weekly | Dependency audit, fails on high or critical advisories in production dependencies. |
| Daily | Archive mirror and a restore drill that verifies every hash. |
| Manual | AI evals and the end-to-end AI benchmark, budget check first. |

---

## What is next

9.67 out of 10. The goal is 10.

The older functions that carry complexity debt predate the strict config. No shortcuts needed: split them when you next change them.
