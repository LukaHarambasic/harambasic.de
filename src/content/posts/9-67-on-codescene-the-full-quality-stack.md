---
title: '9.67 on CodeScene: The Full Quality Stack'
description: 'I bet 3.4 out of 10. It scored 9.67. A full inventory of every static check, linter, test guard, ratchet, and agent hook that made it happen.'
image: TODO
published: 2026-12-10
updated: 2026-12-10
tags:
  - Development
tldr: 'TypeScript 7 with every strict flag, Biome + type-aware linting, dead code detection, duplicate detection, secret scanning, CI workflow auditing, custom pattern rules, per-file quality ratchets, mutation tests, and agent guardrails that run on every file an AI edits. CodeScene arrived after all of it was already there.'
---

## The bet

Yesterday we ran CodeScene on an internal project for the first time. Before the results came in, I made a bet with the team: 3.4 out of 10.

It came back at 9.67.

The project is our company brain, an internal tool I have been the main contributor to for a while. I had been dropping this quality stack into it from day one, the same way I do for every new repo. I just never actually measured the score against anything until now.

CodeScene arrived after the quality was already there. Everything below is what produced the number.

---

## One list that runs everywhere

The first thing that prevents drift between local and CI is having a single canonical list of checks. If your CI can run something your laptop does not, or the other way around, you will get surprises.

I keep a `quality.ts` script that owns the full list and exposes named modes. Local git hooks, CI, and the merge queue all call the same script. The modes roughly are:

- **staged** (pre-commit): format, whitespace, workflows
- **push** (pre-push): text, workflows, strictness, risk tiers, doc references
- **affected**: only the checks relevant to what actually changed
- **pr**: Biome and type check over the whole repo, then the affected steps
- **full**: every check, build, coverage, golden suites, canaries

The `affected` mode is the practical one. It maps changed paths to checks. Touch a migration file and Squawk runs. Touch a source file and related unit tests run alongside Biome. Touch a tsconfig and a full typecheck runs. Everything else is skipped. This keeps the fast path under a minute without letting anything slip through.

---

## TypeScript: every strict flag, no exceptions

TypeScript 7 runs `tsc --noEmit` over every `.ts` file. For Vue projects, `vue-tsc` runs alongside it.

I turn on every strict flag. Not "most of them." All of them.

| Flag                                   | What it forces                                  |
| -------------------------------------- | ----------------------------------------------- |
| `strict`                               | The whole strict family.                        |
| `noUncheckedIndexedAccess`             | `arr[i]` and `obj[key]` may be undefined.       |
| `exactOptionalPropertyTypes`           | `x?: T` does not accept an explicit undefined.  |
| `noPropertyAccessFromIndexSignature`   | Index-signature keys must use bracket notation. |
| `noImplicitOverride`                   | `override` is required.                         |
| `noImplicitReturns`                    | Every code path returns.                        |
| `noFallthroughCasesInSwitch`           | No silent fallthrough.                          |
| `noUnusedLocals`, `noUnusedParameters` | No dead variables or parameters.                |
| `allowUnreachableCode: false`          | Unreachable code is an error.                   |
| `noUncheckedSideEffectImports`         | Side-effect imports must resolve.               |
| `erasableSyntaxOnly`                   | No enums, parameter properties, or namespaces.  |
| `isolatedDeclarations`                 | Every export states its type.                   |
| `verbatimModuleSyntax`                 | Imports are not rewritten at emit.              |

`noUncheckedIndexedAccess` is probably the one that catches the most real bugs. You cannot write `arr[i].name` without handling the case where `arr[i]` is undefined. It is annoying at first, then it becomes second nature.

If it compiles, the types hold.

---

## Linting: two tools, two jobs

### Biome

Biome handles formatting and static analysis in one pass. The `all` preset means every rule of every group is at error. Warnings are errors too. Complexity limits are on: functions that are too long, too complex, or take too many parameters fail.

License checking is also on. Every direct dependency needs a declared SPDX licence, and AGPL, GPL, LGPL, and SSPL are refused.

For domain-specific rules that a generic linter cannot know about, I write custom GritQL plugins. No raw HTML element in component files, no route setting its own heading, no ad-hoc width values. These catch the kind of drift you only notice six months later.

Where Biome would overlap with the type-aware linter below, Biome's version is switched off with a reason in config. That part is important: every disabled rule has a written reason, and unused disable comments are errors.

### Type-aware linting

A second linter runs with TypeScript's own type checker, not Biome's inferred types. This catches runtime-class bugs static analysis cannot see: unhandled promises, bad type assertions, import cycles, switch exhaustiveness gaps.

The `typescript` plugin adds `switch-exhaustiveness-check` (a union with no `default` is exhaustive), `strict-boolean-expressions` (only nullable objects), `promise-function-async`, `use-unknown-in-catch-callback-variable`. The `import` plugin adds cycle detection. The `promise` plugin enforces `catch-or-return` and `prefer-await-to-then`.

The two linters cover different ground on purpose. Running both costs a few seconds. Skipping one leaves a blind spot.

---

## Architecture as code

Forbidden-import rules enforce the architecture as code. No circular imports. No library code importing UI. No server functions importing components. No production code depending on a devDependency. No imports of retired libraries.

Known violations sit in a baseline file. Every new violation fails. Existing ones can only shrink. When you clean one up, the baseline records the lower number, and the slack is gone.

The import graph also drives scoping. Test suites for invoicing and accounting follow the import graph of their entry points, so they only re-run when something they actually depend on has changed.

---

## Dead code

knip finds unused files, exports, dependencies, re-exports, type-only imports, enum members, and duplicate exports. `includeEntryExports: true` means nothing gets a free pass for being in an entry file. If it is not used, it fails.

I also run a second pass for code that only tests reach. knip counts test files as users, so production-unreachable exports are invisible to the default run. That is a separate ratcheted baseline.

---

## Duplication

jscpd runs over TypeScript, Vue, and CSS. Any clone above 50 tokens or 5 lines fails. The threshold is zero. Clone counts are ratcheted per file pair and can only shrink.

There is a canary test that proves oversized files are not silently skipped. That one exists because I discovered the hard way that large files can fall below jscpd's radar.

---

## Security checks

**secretlint** scans every file git would commit for leaked credentials. The recommended preset is enough. No configuration needed.

**actionlint** checks GitHub Actions syntax, expressions, and shell steps. **zizmor** runs `--offline --persona=pedantic` and catches template injection, credentials exposed in the checkout, excessive permissions, unpinned actions, missing concurrency groups. CI also runs zizmor's online audits. Both binaries are fetched and checksum-verified.

A workflow check enforces that every `uses:` is pinned to a commit SHA with a version comment. Floating tags are not allowed.

---

## Custom pattern rules

This is where project-specific discipline lives. Standard linters do not know your domain. Pattern rules do.

Each rule is a per-file ratchet. Examples:

| Rule                             | Catches                                                                      |
| -------------------------------- | ---------------------------------------------------------------------------- |
| `money-rounding`                 | Direct `Math.round(x*100)/100` instead of a shared `roundMoney` helper       |
| `utc-calendar-day`               | `toISOString().slice(0,10)` where a timezone-aware date is needed            |
| `env-literal-fallback`           | `process.env.X ?? "default"` patterns that bypass the env manifest           |
| `rate-limit-rpc-outside-limiter` | Rate limit RPC calls that skip the shared `withRateLimit` wrapper            |
| `select-all-columns-in-hook`     | `select("*")` on large tables in data-fetching hooks                         |
| `await-in-route-loader`          | Blocking `await` in route loaders                                            |
| `fixed-ports`                    | Hard-coded port numbers in test servers                                      |
| `git-z`                          | `git` calls listing file names without `-z`, which breaks on non-ASCII paths |
| `skipped-tests`                  | `xit`, `xtest`, `xdescribe` in test files                                    |
| `no-dashes`                      | Em or en dashes in code, workflows, JSON, or Markdown                        |

These accumulate over time. Each one was added after a real incident or a close call.

There is also a bespoke rule engine for structural constraints: package scripts must be `bun`, `node`, or a local binary (no inline shell operators), every env var the code reads must be declared in a central manifest, every lint suppression must have a written reason, `@ts-ignore` and `@ts-nocheck` are banned.

---

## Tests

### Unit tests with a preload guard

Every test file shares four guards:

1. A test with no assertion fails.
2. A `fetch` to any host other than loopback throws.
3. Spawning external CLIs throws.
4. Under CI, a skipped test fails.

The first one is the most important. A test that passes without asserting anything is a passing lie, and they sneak in more often than you would expect.

### Timezone run

The full suite runs twice: once in the default timezone, once in Europe/Copenhagen. Local and UTC dates diverge there. Any test that encodes the wrong timezone assumption shows up on the second run.

### Database tests

pgTAP files run against a fresh database built from the branch's migrations. The sweep checks that every table has RLS enabled, there is an allowlist of functions authenticated roles may execute, and no plaintext token columns exist.

### Browser tests

Playwright specs run against the production build. `affected` mode maps changed areas to relevant specs so the full suite does not run on every PR. A production smoke run follows every deploy, with automatic rollback on failure.

### Coverage ratchet

Coverage is tracked per file against a baseline. A file may fall at most 2 percentage points below its baseline. New files need 80%. Per-workspace floors exist and can only go up.

### Mutation tests

Each mutation changes one line in a gate or refusal. A named test must go red. If it does not, the test was not checking what it claimed. This runs weekly.

### AI evals

Every pipeline agent runs as it would in production, checked deterministically and by a judge model. Every Claude skill is evaluated with and without it. A check prevents an AI-related change from shipping without a corresponding eval. Results go to a dashboard and run weekly.

---

## The ratchet system

This is the thing that ties everything else together.

A `quality-baseline.json` records per file: lint suppression counts, untested public functions, missing eval cases, clone pairs, line coverage. Every count can only go down.

A new entry in the baseline fails lint until `--update-baseline` records it. A removed entry fails lint until the removal is recorded. This means every quality change is visible in review. Regressions cannot sneak past, and improvements are locked in permanently.

The same principle applies to architecture violations, duplicate counts, known rule hits, pattern rule counts, and bundle size.

---

## The checks that guard the checks

### Strictness guard

A strictness check runs in every gate and fails when a change weakens a check. It catches new suppressions, config loosening (Biome rules turned off, tsconfig flags disabled, coverage thresholds lowered, baselines raised), and workflow sabotage (`--no-verify`, `|| true`, `continue-on-error`, deleted check steps).

You cannot quietly make the checks easier.

### Rule canaries

Each canary seeds a real mistake into a throwaway worktree and verifies the check catches it, with a control run on the unchanged tree confirming it passes clean. Canaries cover architecture rules, Biome rules and plugins, bundle budgets, changelog requirements, duplicate detection, design system rules, pattern rules, strictness cases, and workflow checks. A new rule must ship with its canary.

### Mandatory fresh review

A large or critical change gets reviewed by Claude Opus in a headless session with read-only tools and none of the author's context. Findings follow a schema: file, line, summary, failure, fix. A landing gate refuses `gh pr create` or merge until both the review and the full affected check have passed.

---

## Agent guardrails

This is the part that makes AI-assisted development workable in practice.

A set of hooks in `.claude/hooks/` runs at different points in the agent's work loop. The most important one: `check-edited.ts` runs the linters on every file the agent edits and returns the findings immediately. The agent sees the result before its next action. It does not need a CI run to discover a type error or a lint violation.

A `lesson-checkpoint.ts` stop hook asks the agent to record a lesson after an error or correction. Those lessons live in `.claude/lessons/` with file globs and keywords. 50+ recorded lessons from past mistakes inject automatically on session start when the relevant paths are touched.

There are also hooks that load the governing `CLAUDE.md` before a new file is written, hold `gh pr create` until required checks pass, and ask for a lesson after every merge.

The quality gate runs whether a human or a model wrote the code. The linter does not know the difference and does not care.

---

## Scheduled sweeps

| When     | What                                                                                                                     |
| -------- | ------------------------------------------------------------------------------------------------------------------------ |
| Every PR | Type check and repo rules required. Full static and unit tests on dispatch.                                              |
| Weekly   | Full suite on main: every static check, full unit coverage, database, golden documents, e2e, canaries. Slack on failure. |
| Weekly   | Performance benchmark against a production build, compared with a baseline. Slack on regression.                         |
| Weekly   | Dependency audit, fails on high or critical advisories in production dependencies.                                       |
| Daily    | Archive mirror and a restore drill that verifies every hash.                                                             |
| Manual   | AI evals and the end-to-end AI benchmark, budget check first.                                                            |

---

## What is next

9.67 out of 10. The goal is 10.

There are a few hundred older functions that carry complexity debt. They predate the strict config. No shortcuts are needed: split them when you next change them, and the ratchet records the improvement. The number will come down.
