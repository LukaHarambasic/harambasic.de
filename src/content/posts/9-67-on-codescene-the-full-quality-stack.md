---
title: '9.67 on CodeScene: The Full Quality Stack'
description: 'I guessed 3.4 out of 10. It scored 9.67. Every static check, linter, test guard, ratchet, and agent hook behind that number, in one list.'
image: TODO
published: 2026-12-10
updated: 2026-12-10
tags:
  - Development
tldr: 'I guessed 3.4 out of 10 on CodeScene. It came back at 9.67. This is the full list of checks behind it: strict TypeScript, two linters, architecture rules, dead code and duplication detection, secret and CI scanning, custom pattern rules, per-file ratchets, test guards, and agent guardrails. A short overview for humans, the rest is a reference for your agents.'
---

We ran [CodeScene](https://codescene.com) on one of our internal projects for the first time. Before the results came in, I told a colleague I guessed it would land somewhere around 3.4 out of 10.

It came back at 9.67.

The project is our company brain, an internal tool I built. From day one I tried to put in a lot of static checks, and a wide variety of them, mainly to keep the amount of AI slop down. I have been doing the same in other projects. But I had never actually measured any of it. So I was kind of fascinated to see that it really paid off.

That made me pull everything from this project and from another personal one together into one cohesive list.

A heads-up on what follows. This first part is for humans: what the stack is and how it hangs together. After that it turns into a list of things, which honestly is not that interesting to read top to bottom. But it should do a good job for your agents, and for my future agents the next time I set up a repo.

It is mainly for JavaScript and TypeScript projects. Both projects are full stack: one is built on TanStack, the other on Vue with a small service next to it.

## The stack at a glance

- [**Strict type checking**](#strict-type-checking): every footgun flag on. If it compiles, the types hold.
- [**Static analysis**](#static-analysis): formatting and type-aware correctness run in parallel, with custom domain rules on top.
- [**Architecture enforcement**](#architecture-enforcement): forbidden-import rules that encode the structure as code.
- [**Dead code detection**](#dead-code-detection): unused exports, files, and dependencies all fail.
- [**Duplication detection**](#duplication-detection): copy-paste above a threshold fails.
- [**Secret and CI security**](#secret-and-ci-security): scans for leaked credentials, CI injections, loose permissions, and unpinned actions.
- [**Custom pattern rules**](#custom-pattern-rules): drift rules specific to the domain, each one a ratchet per file.
- [**Quality ratchets**](#quality-ratchets): bad-code counts are baselined per file. They can only shrink, never grow.
- [**Test quality guards**](#test-quality-guards): mutation tests and AI evals, and every gate is tested with real mistakes.
- [**Agent guardrails**](#agent-guardrails): every file the AI edits gets linted immediately, and past mistakes come back as lessons on session start.

## When it runs

The first thing that prevents drift between local and CI is a single canonical list of checks. If your CI can run something your laptop does not, or the other way around, you will get surprises.

I keep a `quality.ts` script that owns the full list and exposes named modes. Local git hooks, CI, and the merge queue all call the same script. The modes roughly are:

- **staged** (pre-commit): format, whitespace, workflows
- **push** (pre-push): text, workflows, strictness, risk tiers, doc references
- **affected**: only the checks relevant to what actually changed
- **pr**: Biome and type check over the whole repo, then the affected steps
- **full**: every check, build, coverage, golden-file suites, canaries

The `affected` mode is the practical one. It maps changed paths to checks. Touch a migration file and Squawk runs. Touch a source file and the related unit tests run alongside Biome. Touch a tsconfig and a full type check runs. Everything else is skipped. This keeps the fast path under a minute without letting anything slip through.

The slow and expensive parts run on a schedule:

| When     | What                                                                                                                 |
| -------- | -------------------------------------------------------------------------------------------------------------------- |
| Every PR | Type check and repo rules required. Full static and unit tests on dispatch.                                          |
| Weekly   | Full suite on main: every static check, full unit coverage, database, golden files, e2e, canaries. Slack on failure. |
| Weekly   | Performance benchmark against a production build, compared with a baseline. Slack on regression.                     |
| Weekly   | Dependency audit, fails on high or critical advisories in production dependencies.                                   |
| Daily    | Backup mirror and a restore drill that verifies every hash.                                                          |
| Manual   | AI evals and the end-to-end AI benchmark, budget check first.                                                        |

From here on it is the reference part, one section per item in the list above.

## Strict type checking

TypeScript 7 runs `tsc --noEmit` over every `.ts` file.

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

## Static analysis

Two linters with two different jobs. They run in parallel.

### Biome

Biome handles formatting and static analysis in one pass. The `all` preset means every rule of every group is at error. Warnings are errors too. Complexity limits are on: functions that are too long, too complex, or take too many parameters fail.

License checking is also on. Every direct dependency needs a declared SPDX license, and AGPL, GPL, LGPL, and SSPL are refused.

For domain-specific rules that a generic linter cannot know about, I write custom GritQL plugins. No raw HTML element in component files, no route setting its own heading, no ad-hoc width values. These catch the kind of drift you only notice six months later.

Where Biome would overlap with the type-aware linter below, Biome's version is switched off with a reason in config. That part is important: every disabled rule has a written reason, and unused disable comments are errors.

### Type-aware linting

A second linter runs with TypeScript's own type checker, not Biome's inferred types. This catches runtime-class bugs static analysis cannot see: unhandled promises, bad type assertions, import cycles, switch exhaustiveness gaps.

The `typescript` plugin adds `switch-exhaustiveness-check` (a union with no `default` is exhaustive), `strict-boolean-expressions` (only nullable objects), `promise-function-async`, and `use-unknown-in-catch-callback-variable`. The `import` plugin adds cycle detection. The `promise` plugin enforces `catch-or-return` and `prefer-await-to-then`.

The two linters cover different ground on purpose. Running both costs a few seconds. Skipping one leaves a blind spot.

## Architecture enforcement

Forbidden-import rules encode the structure as code. No circular imports. No library code importing UI. No server functions importing components. No production code depending on a devDependency. No imports of retired libraries.

Known violations sit in a baseline file. Every new violation fails. Existing ones can only shrink. When you clean one up, the baseline records the lower number, and the slack is gone.

The import graph also drives scoping. Expensive test suites follow the import graph of their entry points, so they only re-run when something they actually depend on has changed.

## Dead code detection

knip finds unused files, exports, dependencies, re-exports, type-only imports, enum members, and duplicate exports. `includeEntryExports: true` means nothing gets a free pass for being in an entry file. If it is not used, it fails.

I also run a second pass for code that only tests reach. knip counts test files as users, so exports that production never reaches are invisible to the default run. That pass has its own ratcheted baseline.

## Duplication detection

jscpd runs over TypeScript and CSS. Any clone above 50 tokens or 5 lines fails. The threshold is zero. Clone counts are ratcheted per file pair and can only shrink.

There is a canary test that proves oversized files are not silently skipped. That one exists because I found out the hard way that large files can fall below jscpd's radar.

## Secret and CI security

**secretlint** scans every file git would commit for leaked credentials. The recommended preset is enough. No configuration needed.

**actionlint** checks GitHub Actions syntax, expressions, and shell steps. **zizmor** runs `--offline --persona=pedantic` and catches template injection, credentials exposed in the checkout, excessive permissions, unpinned actions, and missing concurrency groups. CI also runs zizmor's online audits. Both binaries are fetched and checksum-verified.

A workflow check enforces that every `uses:` is pinned to a commit SHA with a version comment. Floating tags are not allowed.

## Custom pattern rules

This is where project-specific discipline lives. Standard linters do not know your domain. Pattern rules do.

Each rule is a per-file ratchet. Some examples:

| Rule                             | Catches                                                                      |
| -------------------------------- | ---------------------------------------------------------------------------- |
| `money-rounding`                 | Direct `Math.round(x*100)/100` instead of a shared `roundMoney` helper       |
| `utc-calendar-day`               | `toISOString().slice(0,10)` where a timezone-aware date is needed            |
| `env-literal-fallback`           | `process.env.X ?? "default"` patterns that bypass the env manifest           |
| `rate-limit-rpc-outside-limiter` | Rate limit RPC calls that skip the shared `withRateLimit` wrapper            |
| `select-all-columns`             | `select("*")` on large tables in data-fetching code                          |
| `await-in-route-loader`          | Blocking `await` in route loaders                                            |
| `fixed-ports`                    | Hard-coded port numbers in test servers                                      |
| `git-z`                          | `git` calls listing file names without `-z`, which breaks on non-ASCII paths |
| `skipped-tests`                  | `xit`, `xtest`, `xdescribe` in test files                                    |
| `no-dashes`                      | Em or en dashes in code, workflows, JSON, or Markdown                        |

These accumulate over time. Each one was added after a real incident or a close call.

There is also a bespoke rule engine for structural constraints: package scripts must be `bun`, `node`, or a local binary (no inline shell operators), every env var the code reads must be declared in a central manifest, every lint suppression must have a written reason, and `@ts-ignore` and `@ts-nocheck` are banned.

## Quality ratchets

This is the thing that ties everything else together.

A `quality-baseline.json` records per file: lint suppression counts, untested public functions, missing eval cases, clone pairs, and line coverage. Every bad count can only go down, and coverage can only go up.

A new entry in the baseline fails lint until `--update-baseline` records it. A removed entry fails lint until the removal is recorded. This means every quality change is visible in review. Regressions cannot sneak past, and improvements are locked in permanently.

The same principle applies to architecture violations, duplicate counts, known rule hits, pattern rule counts, and bundle size.

### Strictness guard

A strictness check runs in every gate and fails when a change weakens a check. It catches new suppressions, config loosening (Biome rules turned off, tsconfig flags disabled, coverage thresholds lowered, baselines raised), and workflow sabotage (`--no-verify`, `|| true`, `continue-on-error`, deleted check steps).

You cannot quietly make the checks easier.

## Test quality guards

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

pgTAP files run against a fresh database built from the branch's migrations. The sweep checks that every table has RLS enabled, that only an allowlist of functions can be executed by authenticated roles, and that no plaintext token columns exist.

### Browser tests

Playwright specs run against the production build. `affected` mode maps changed areas to the relevant specs, so the full suite does not run on every PR. A production smoke run follows every deploy, with automatic rollback on failure.

### Coverage ratchet

Coverage is tracked per file against a baseline. A file may fall at most 2 percentage points below its baseline. New files need 80%. Per-workspace floors exist and can only go up.

### Mutation tests

Each mutation changes one line in a gate or refusal. A named test must go red. If it does not, the test was not checking what it claimed. This runs weekly.

### AI evals

Every AI agent in the product runs as it would in production, checked deterministically and by a judge model. Every Claude skill is evaluated with and without it. A check prevents an AI-related change from shipping without a corresponding eval. Results go to a dashboard, and the suite runs weekly.

### Rule canaries

Each canary seeds a real mistake into a throwaway worktree and verifies the check catches it, with a control run on the unchanged tree confirming it passes clean. Canaries cover architecture rules, Biome rules and plugins, bundle budgets, changelog requirements, duplicate detection, design system rules, pattern rules, strictness cases, and workflow checks. A new rule must ship with its canary.

## Agent guardrails

This is the part that makes AI-assisted development workable in practice.

A set of hooks in `.claude/hooks/` runs at different points in the agent's work loop. The most important one: `check-edited.ts` runs the linters on every file the agent edits and returns the findings immediately. The agent sees the result before its next action. It does not need a CI run to discover a type error or a lint violation.

A `lesson-checkpoint.ts` stop hook asks the agent to record a lesson after an error or correction. Those lessons live in `.claude/lessons/` with file globs and keywords. 50+ recorded lessons from past mistakes inject automatically on session start when the relevant paths are touched.

There are also hooks that load the governing `CLAUDE.md` before a new file is written, hold `gh pr create` until required checks pass, and ask for a lesson after every merge.

### Mandatory fresh review

A large or critical change gets reviewed by Claude Opus in a headless session with read-only tools and none of the author's context. Findings follow a schema: file, line, summary, failure, fix. A landing gate refuses `gh pr create` or merge until both the review and the full affected check have passed.

The quality gate runs whether a human or a model wrote the code. The linter does not know the difference and does not care.

## What is next

9.67 out of 10. The goal is 10.

There are still a few hundred older functions that carry complexity debt. They predate the strict config. No shortcuts are needed: split them when you next change them, and the ratchet records the improvement. The debt can only go down from here.
