---
title: '9.67 on CodeScene: The Full Quality Stack'
description: 'I guessed 3.4 out of 10. It scored 9.67. Every static check, linter, test guard, ratchet, and agent hook behind that number, in one list.'
image: TODO
published: 2026-12-10
updated: 2026-12-10
tags:
  - Development
tldr: 'I guessed 3.4 out of 10 on CodeScene. It came back at 9.67. This is the full list of checks behind it, merged from two TypeScript projects into one setup: strict TypeScript, Biome plus type-aware linting, architecture rules, dead code and duplication detection, secret and CI scanning, custom pattern rules, per-file ratchets, test guards, and agent guardrails. A short overview for humans, the rest is a reference for your agents.'
---

We ran [CodeScene](https://codescene.com) on one of our internal projects for the first time. Before the results came in, I told a colleague I guessed it would land somewhere around 3.4 out of 10.

It came back at 9.67.

The project is our company brain, an internal tool I built. From day one I tried to put in a lot of static checks, and a wide variety of them, mainly to keep the amount of AI slop down. I have been doing the same in other projects. But I had never actually measured any of it. So I was kind of fascinated to see that it really paid off.

That made me pull everything from this project and from another personal one together into one cohesive list. The two grew separately, so neither runs every piece yet. Where they made different choices, the list below takes the stricter one.

A heads-up on what follows. This first part is for humans: what the stack is and how it hangs together. After that it turns into a list of things, which honestly is not that interesting to read top to bottom. But it should do a good job for your agents, and for my future agents the next time I set up a repo.

It is mainly for JavaScript and TypeScript projects. Both projects are full stack: one is built on TanStack with a Postgres database, the other on Vue with a small service next to it.

## The stack at a glance

- [**Strict type checking**](#strict-type-checking): every footgun flag on. If it compiles, the types hold.
- [**Static analysis**](#static-analysis): formatting and type-aware correctness run in parallel, with custom domain rules on top.
- [**Architecture enforcement**](#architecture-enforcement): forbidden-import rules that encode the structure as code.
- [**Dead code detection**](#dead-code-detection): unused exports, files, and dependencies all fail.
- [**Duplication detection**](#duplication-detection): copy-paste above a threshold fails.
- [**Secret and CI security**](#secret-and-ci-security): scans for leaked credentials, CI injections, loose permissions, and unpinned actions.
- [**Custom pattern rules**](#custom-pattern-rules): drift rules specific to the domain, each one written after a real incident.
- [**Quality ratchets**](#quality-ratchets): bad-code counts are baselined per file. They can only shrink, never grow.
- [**Test quality guards**](#test-quality-guards): mutation tests and AI evals, and every gate is tested with real mistakes.
- [**Agent guardrails**](#agent-guardrails): every file the AI edits gets linted immediately, and past mistakes come back as lessons when the agent touches the same code.

## When it runs

Everything starts from one script that owns the full list of checks. If your CI can run something your laptop does not, or the other way around, you will get surprises. So git hooks, CI, and the agent all call the same `quality.ts`, just with a different mode:

| Mode       | Called by       | Runs                                                                                            |
| ---------- | --------------- | ----------------------------------------------------------------------------------------------- |
| `staged`   | pre-commit hook | `git diff --cached --check`, text files, workflows, the strictness guard, Biome on staged files |
| `push`     | pre-push hook   | text files, workflows, strictness, risk tiers, changelog entries, doc references                |
| `affected` | the agent, CI   | only the checks the changed paths map to                                                        |
| `pr`       | CI              | Biome and TypeScript over the whole repo, then every `affected` step                            |
| `static`   | CI, by hand     | every static check, in parallel, with one summary table and a finding count per tool            |
| `build`    | CI              | the build, the CSP nonce in the output, the app shell size                                      |
| `full`     | weekly          | all of the above, plus coverage, golden-file suites, and rule canaries                          |

The git hooks are one line each:

```sh
bun run check:staged   # pre-commit
bun run check:push     # pre-push
```

`affected` is the practical one. It maps changed paths to checks:

```ts
if (matches(/^db\/migrations\//)) run('migration lint', ['bun', 'run', 'check:migrations']);
if (matches(/^(src\/lib\/ai|evals)\//))
	run('AI changes ship evals', ['bun', 'run', 'check:ai-evals']);
if (matches(/\.(ts|tsx)$|^(package\.json|bun\.lock|tsconfig.*\.json)/))
	run('TypeScript', ['bun', 'run', 'typecheck']);
```

A passing `affected` run writes a stamp for the exact files it checked. The agent cannot open a pull request without that stamp (see [agent guardrails](#agent-guardrails)).

The slow and expensive parts run on a label or a schedule:

| When                          | What                                                                                                                                    |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Every PR                      | Secret scan, workflow audit, the `pr` mode, related unit tests in timed shards. Required on `main` by a ruleset. Drafts run nothing.    |
| PR with a `slow-suites` label | Browser suite and rule canaries.                                                                                                        |
| On dispatch                   | The full check on Windows and macOS as well. A macOS minute costs ten Linux minutes, so not on every PR.                                |
| Weekly                        | The `full` mode on `main`: every static check, build, coverage in four shards, database, golden files, e2e, canaries. Slack on failure. |
| Weekly                        | Mutation tests.                                                                                                                         |
| Weekly                        | Dependency audit. Only an advisory in a production dependency fails.                                                                    |
| Weekly                        | Performance benchmark of a production build against a baseline. Slack on regression.                                                    |
| Weekly                        | AI evals, budget check first, because every run costs model spend.                                                                      |
| Daily and monthly             | A daily backup mirror, and a monthly restore drill that verifies every hash.                                                            |

One small CI detail: only a PR's superseded run gets cancelled. A run on `main` must finish, because a cancelled one once left a merged commit unchecked.

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

From here on it is the reference part, one section per item in the list above.

## Strict type checking

TypeScript 7 runs `tsc --noEmit` over the whole repo, with every strict flag on:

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
| `allowUnusedLabels: false`             | Unused labels are an error.                     |
| `noUncheckedSideEffectImports`         | Side-effect imports must resolve.               |
| `erasableSyntaxOnly`                   | No enums, parameter properties, or namespaces.  |
| `isolatedDeclarations`                 | Every export states its type.                   |
| `verbatimModuleSyntax`                 | Imports are not rewritten at emit.              |

`skipLibCheck` stays on. The checks are for your code, not for `node_modules`.

`noUncheckedIndexedAccess` is probably the one that catches the most real bugs. You cannot write `arr[i].name` without handling the case where `arr[i]` is undefined. It is annoying at first, then it becomes second nature.

`erasableSyntaxOnly` has a practical reason: Node's type stripping can then run every file as it is.

One gotcha bit me here. TypeScript's globs skip dot folders, so the agent hooks under `.claude/` were never type checked. Framework files like `.vue` need their own checker project too. Bun runs TypeScript without checking it, so the mistake stays invisible. Now a check fails any `.ts`, `.mts`, or `.vue` file that no typecheck project includes.

If it compiles, the types hold.

## Static analysis

Two linters, running in parallel. Biome for formatting and most rules, oxlint for the rules that need the compiler's real types.

### Biome

Biome runs with the `all` preset and `--error-on-warnings`. Every rule of every group is at error:

```jsonc
"linter": {
  "domains": {
    "project": "all", "test": "all", "types": "all",
    // Frameworks this repo does not use: their rules would misread plain code.
    "astro": "none", "next": "none", "svelte": "none"
  },
  "rules": {
    "preset": "all",
    "a11y": "error", "complexity": "error", "correctness": "error", "nursery": "error",
    "performance": "error", "security": "error", "style": "error", "suspicious": "error"
  }
}
```

With `all`, you will switch rules off. Every one of them gets a reason in the config, and they fall into four kinds:

1. **They contradict the platform.** `noNodejsModules`, `noProcessGlobal`, and `noConsole` make no sense in a repo of Node and Bun CLIs.
2. **Another tool owns the check with better information.** Type-aware rules go to oxlint, unresolved imports to TypeScript and knip, `noSecrets` to secretlint.
3. **They contradict a stricter rule.** `useLiteralKeys` fights `noPropertyAccessFromIndexSignature`. `useDefaultSwitchClause` fights `switch-exhaustiveness-check`.
4. **Pure style with no checkable benefit.** `noTernary`, `noMagicNumbers`, `useExplicitType`, and friends.

What that looks like in the config:

```jsonc
"complexity": {
  // Contradicts TypeScript's noPropertyAccessFromIndexSignature, which requires
  // obj['key'] for index-signature keys; Biome cannot tell those apart without types.
  "useLiteralKeys": "off"
},
"nursery": {
  // oxlint runs these checks with the TypeScript compiler's real types
  // (.oxlintrc.json, typeAware); Biome's inferred types would report the same code twice
  // or guess wrong.
  "noFloatingPromises": "off",
  "noMisusedPromises": "off"
},
"style": {
  // A default clause defeats typescript/switch-exhaustiveness-check (oxlint).
  "useDefaultSwitchClause": "off"
}
```

A rule you are not clean on yet is not switched off either. It goes on the [ratchet](#quality-ratchets), which counts its hits per file and lets them only fall.

License checking is on too. Direct dependencies must declare an SPDX license, and copyleft ones are refused:

```jsonc
// Direct dependencies must carry an SPDX licence; copyleft ones are refused outright.
"noUntrustedLicenses": {
  "level": "error",
  "options": { "deny": ["AGPL-3.0-only", "GPL-3.0-only", "LGPL-3.0-only", "SSPL-1.0" /* and the -or-later variants */] }
}
```

Complexity limits are on: cognitive complexity, lines per function, lines per file, and parameter count.

For rules no generic linter knows, Biome takes custom GritQL plugins, scoped by path. A route may not set its own heading or its own page width ("Width is a layout concern"). And no raw HTML element anywhere in the app, so everything goes through the design system:

```txt
language js

or {
  `<$tag $props>$_</$close>`,
  `<$tag $props />`
} where {
  $tag <: r"[a-z][a-zA-Z0-9]*",
  $filename <: not r".*/__tests__/.*",
  $filename <: not r".*\.test\.tsx",
  register_diagnostic(
    span = $tag,
    message = "No intrinsic JSX element in the app. Compose from the design system instead.",
    severity = "error"
  )
}
```

### Type-aware linting

oxlint runs next to Biome with `typeAware` on. That uses tsgolint, so the rules see TypeScript 7's real types, not inferred ones:

```json
{
	"plugins": ["eslint", "typescript", "unicorn", "oxc", "import", "promise", "node", "jest"],
	"options": { "typeAware": true, "denyWarnings": true, "reportUnusedDisableDirectives": "error" },
	"categories": {
		"correctness": "error",
		"suspicious": "error",
		"pedantic": "error",
		"perf": "error",
		"nursery": "error"
	}
}
```

On top of the categories come the strict opt-in rules: `typescript/strict-boolean-expressions` (only nullable objects may be used as a condition), `typescript/switch-exhaustiveness-check` (a `default` does not count as exhaustive for a union), `typescript/consistent-type-assertions` (no object literal assertions), `typescript/promise-function-async`, `typescript/use-unknown-in-catch-callback-variable`, `import/no-cycle`, `import/no-commonjs`, `promise/catch-or-return`, `promise/prefer-await-to-then`, and `promise/no-nesting`.

The off switches have reasons here as well. Size and complexity rules are off because Biome owns them, so each finding is counted once. `prefer-readonly-parameter-types` is off because it flags every library type.

## Architecture enforcement

dependency-cruiser encodes the structure: forbidden-import rules, every one at `error`, and every one with a comment that says what to do instead. A selection:

| Rule                      | Forbids                                                                |
| ------------------------- | ---------------------------------------------------------------------- |
| `no-circular`             | import cycles                                                          |
| `lib-no-ui`               | shared library code importing components, routes, or hooks             |
| `lib-no-framework`        | shared library code importing UI framework packages                    |
| `server-functions-no-ui`  | server functions importing components, routes, or hooks                |
| `components-no-routes`    | components importing routes                                            |
| `ui-no-db-client`         | components and pages calling the database client directly              |
| `no-retired-ui-libraries` | any import of a library you moved away from                            |
| `primitives-no-composed`  | design system primitives importing composed components or layouts      |
| `prod-no-dev-dependency`  | production code importing a devDependency, unless the import is a type |

Two of them in full:

```js
{
	name: 'ui-no-db-client',
	severity: 'error',
	comment: 'Components and pages read and write through hooks or server functions, which own the query keys, sanitizing and invalidation. Move the database call into src/hooks or src/server-functions.',
	from: { path: '^src/(components/|routes/(?!api[.]))' },
	to: { path: '^src/lib/db[.]ts$' },
},
{
	name: 'prod-no-dev-dependency',
	severity: 'error',
	comment: 'Production code may not import a devDependency. Move the package to dependencies, or move the code out of the production tree.',
	from: { path: '^src/' },
	to: { dependencyTypes: ['npm-dev'], dependencyTypesNot: ['type-only'] },
},
```

Known violations sit in a baseline file. Every new violation fails. Existing ones can only shrink.

In a monorepo of tools and feature areas, one more boundary: shared tools never import feature code.

The import graph also drives scoping. Slow suites follow the import graph of their entry points, so CI runs them only when a file they actually reach has changed.

## Dead code detection

knip, with every issue type at error:

```json
{
	"includeEntryExports": true,
	"ignoreExportsUsedInFile": false,
	"treatConfigHintsAsErrors": true,
	"rules": {
		"files": "error",
		"dependencies": "error",
		"devDependencies": "error",
		"unlisted": "error",
		"binaries": "error",
		"unresolved": "error",
		"exports": "error",
		"nsExports": "error",
		"types": "error",
		"nsTypes": "error",
		"enumMembers": "error",
		"duplicates": "error"
	}
}
```

`includeEntryExports: true` means nothing gets a free pass for being in an entry file. Entry points knip cannot infer, like files a loader reads by path, are listed explicitly per workspace.

knip counts test files as users, so code that only tests reach looks alive. A second pass in production mode finds exactly that, with its own per-file baseline. And from the other side: every public export must be referenced by a test.

In a monorepo, **sherif** catches manifest drift: mismatched versions across workspaces, unordered dependencies, packages without a manifest.

## Duplication detection

jscpd, as strict as it goes:

```json
{
	"format": ["typescript", "vue", "css"],
	"minTokens": 50,
	"minLines": 5,
	"threshold": 0,
	"exitCode": 1,
	"gitignore": true,
	"failOnEmpty": true
}
```

Existing clones are counted per pair of files on the baseline. Each pair is keyed by the two paths plus a hash of the normalized fragment, so a new copy in an existing pair fails too. The message says what to do: extract the shared code instead.

Guard against jscpd quietly scanning nothing. `failOnEmpty` is one half. The other half is a canary that removes the `maxLines` setting and expects the check to fail on a 2,900-line file, which jscpd's default limit would skip without a word.

## Secret and CI security

**Secrets.** secretlint with nothing but the recommended preset, run over every file `git ls-files` lists. In CI, gitleaks as a second scanner, downloaded and checked against its SHA-256. Its allowlists match literal values, never paths, and each one says why:

```toml
# Every allowlist here matches on content, never on a path. gitleaks honours a
# `paths` entry on its own even under `condition = "AND"`, so a path scoped
# allowlist quietly exempts every secret a file gains later.
```

**Workflow audits.** actionlint and zizmor run as official release binaries, fetched and checksum-verified by the quality script, because "no npm package of either is trustworthy". zizmor runs with `--offline --persona=pedantic` locally, and its online audits (impostor commits, known-vulnerable actions, ref confusion) run in CI with the read-only job token. Exactly one audit is disabled, with its reason:

```yaml
rules:
  # actionlint 1.7.12 does not parse the "$/" self-repository syntax yet, so the fix this audit
  # asks for would break the actionlint half of the same check. Nothing else is disabled.
  self-repository:
    disable: true
```

**Workflow rules.** On top of the audits, a custom rule checks every workflow: each `uses:` pinned to a 40-character commit SHA with a version comment, top-level `permissions`, a `timeout-minutes` on every job, and `run:` steps that are single commands with no shell operators and no `${{ }}` (values go through `env:`). Workflow files follow a `<prefix>-<what>.yml` naming scheme, and `name:` equals the file name. A job that passes:

```yaml
permissions:
  contents: read # the checkout of this private repository
jobs:
  gate:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: ./.github/actions/setup
      - run: bun run typecheck
      - run: bun run repo-rules
```

**Dependencies.** A weekly `bun audit --audit-level=high`, where only an advisory in a production dependency fails the job.

## Custom pattern rules

This is where project-specific discipline lives. Standard linters do not know your domain. Pattern rules do. Each one was added after a real incident or a close call, and each one says what to do instead. A selection:

| Rule                             | Catches                                                                         |
| -------------------------------- | ------------------------------------------------------------------------------- |
| `money-rounding`                 | `Math.round(x * 100) / 100` instead of the shared `roundMoney` helper           |
| `utc-calendar-day`               | `toISOString().slice(0, 10)`, which cuts a calendar day in UTC, not local time  |
| `env-literal-fallback`           | `process.env.X ?? 'default'`, which hides a missing variable                    |
| `comment-only-catch`             | an empty or comment-only `catch`, which hides the failure                       |
| `hand-rolled-hash`               | a local hashing helper instead of the shared one                                |
| `rate-limit-rpc-outside-limiter` | rate limit calls that skip the shared wrapper, which fails closed               |
| `moving-time-in-query-key`       | the current time in a query key, which misses the cache on every render         |
| `await-in-route-loader`          | a blocking `await` in a route loader. Prefetch instead, so the page renders now |
| `fixed-ports`                    | a fixed port in a test server. Bind port 0 and read the real port back          |
| `git-z`                          | `git ls-files` or `--name-only` without `-z`, which breaks on non-ASCII paths   |
| `duplicate-helpers`              | a local `slugify` or frontmatter parser, because local copies drift             |
| `tsconfig-coverage`              | a `.ts` or `.vue` file no typecheck project includes                            |

Most rules match on the TypeScript AST, not on text. Each one has a hint for the fix and a per-file ratchet. A text rule is still small:

```ts
fileRule({
	id: 'utc-calendar-day',
	title: 'calendar day cut from a UTC timestamp',
	hint: 'A calendar date is a local date. Use toIsoDate from @/lib/calendar-date, not toISOString().slice(0, 10).',
	match: (source) =>
		regexHits(
			source,
			/\.toISOString\(\s*\)\s*\.\s*(?:(?:slice|substring|substr)\(\s*0\s*,\s*10\s*\)|split\(\s*["'`]T["'`]\s*\)\s*\[\s*0\s*\])/g
		)
});
```

Next to the pattern rules sit **repo rules**: the rules from your `CLAUDE.md` that no off-the-shelf tool knows.

| Rule              | Enforces                                                                                                    |
| ----------------- | ----------------------------------------------------------------------------------------------------------- |
| `package-scripts` | every script is `bun`, `node`, or a local binary, joined only by `&&`; every script file exists and is TS   |
| `text-files`      | UTF-8, no BOM, LF only, a final newline                                                                     |
| `paths`           | no symlinks, no case-only differences, no names Windows refuses, no path over 200 characters                |
| `manifests`       | every `package.json` is private, an ES module, and pins exact versions                                      |
| `env-manifest`    | every env var the code reads, and every secret a workflow uses, is declared in one manifest, and vice versa |
| `suppressions`    | every lint suppression has a reason; `@ts-ignore` and `@ts-nocheck` never                                   |
| `public-tests`    | every public export is referenced by a test                                                                 |
| `evals`           | every skill, agent, and command has an eval case                                                            |
| `instructions`    | size budgets for `CLAUDE.md` files, 200 characters per line, and every relative link resolves               |
| `retired-names`   | a renamed term is gone everywhere, in paths and text                                                        |
| `no-dashes`       | no em or en dash in code, workflows, JSON, or Markdown                                                      |

Each env manifest entry also says how to get the value, and `bun run preflight <task>` prints exactly that when it is missing:

```json
{
	"name": "EXAMPLE_API_KEY",
	"secret": true,
	"tasks": ["site-build", "sync-tickets"],
	"howToGet": "Settings, Security, API: a key with read access.",
	"check": "example"
}
```

The 200-character line limit on instruction files has a nice reason too: "one sentence or clause per line, so two branches that edit a file touch different lines and merge cleanly".

## Quality ratchets

This is the thing that ties everything else together. A count that is bad today gets a per-file baseline, and it can only move in one direction.

`quality-baseline.json` holds, per file: line coverage, suppressions (`biome-ignore`, `@ts-expect-error`, `as unknown as`, `as never`), hits of lint rules not yet at error, and lines in files already over the length limit, which may not grow by a single line. Next to it: clone pairs, pattern rule hits, test-only exports, public exports without a test, skills without an eval, stale doc references, the known architecture violations, the gzipped app shell size, and a latency benchmark.

The ratchet fails in both directions:

> Above the baseline fails (fix the code instead), below it fails too until `bun run repo-rules --update-baseline` locks the lower count in.

Up means a regression. Down means "record your improvement", so every quality change shows up in review.

It also refuses to trust a partial count:

```ts
if ((report.summary.diagnosticsNotPrinted ?? 0) > 0) {
	throw new Error(
		`Biome held back ${report.summary.diagnosticsNotPrinted} diagnostic(s), so the counts are incomplete.`
	);
}
```

Suppressions have a fixed format with a reason:

```ts
// biome-ignore lint/<group>/<rule>: <reason>
// oxlint-disable-next-line <plugin>/<rule> -- <reason>
// @ts-expect-error <reason>          (only tests that feed deliberately invalid input)
```

### Strictness guard

One more check guards the checks. It diffs the change against the base branch and fails on anything that makes a check easier. New suppressions are refused outright: `biome-ignore`, `@ts-expect-error`, `@ts-ignore`, `as any`, `as unknown as`, `jscpd:ignore`, coverage ignores, knip tags, and skipped or focused tests. So is loosening in workflows, hooks, and config:

```ts
{ label: 'failure swallowed', re: /continue-on-error|\|\|\s*true|set \+e|exit 0\b/ },
{ label: 'check flag loosened',
  re: /--(no-verify|passWithNoTests|no-errors-on-unmatched|ignore-known|no-config-hints|include|exclude)\b/ },
{ label: 'step disabled', re: /\bif:\s*(false|\$\{\{\s*false\s*\}\})/ },
{ label: 'compiler option disabled', re: /"\w+"\s*:\s*false/ },
```

It also compares every config structurally: a tsconfig flag turned off, a Biome rule group lowered or a plugin dropped, a jscpd limit raised, a knip issue type no longer reported, a dependency rule removed or lowered, a coverage threshold lowered, a test retry raised, a check script removed, a baseline grown.

You cannot quietly make the checks easier.

## Test quality guards

### A preload guard on every test

`bunfig.toml` preloads one file into every test run. It sets four guards:

1. A test with no assertion fails.
2. A `fetch` to any host other than loopback throws.
3. Spawning `claude`, `gh`, `npx`, or `bunx` throws.
4. Under `CI=true`, a skipped test fails instead of passing quietly.

The core of it:

```ts
beforeEach(() => {
	bunExpect.hasAssertions();
});

const guardedFetch = async (input, init) => {
	const url = init?.unix ? null : nonLoopbackUrl(input);
	if (url !== null) throw new Error(fetchRefusal(url));
	return realFetch(input, init);
};
globalThis.fetch = Object.assign(guardedFetch, realFetch);
```

The first guard is the most important. A test that passes without asserting anything is a passing lie, and they sneak in more often than you would expect. Tests also run without any `.env` file and with every API key forced empty.

### Timezone run

`bun test` pins `TZ=UTC`, and `bun run test:tz` runs the whole suite again under `Europe/Copenhagen`. Any test that encodes the wrong timezone assumption shows up on the second run. The rule for new tests: to prove code picks its own zone, spawn it with a `TZ` that is neither and assert the offset took effect.

### Database tests

pgTAP files run against a fresh database built from the branch's migrations. One sweep holds the security invariants:

```sql
SELECT is_empty( ... tables without RLS ... );
SELECT is_empty( ... tables with RLS but no policy and a client grant ... );
SELECT is_empty( ... SECURITY DEFINER functions not in the allowlist ... );
SELECT is_empty( ... SECURITY DEFINER functions without a pinned search_path ... );
```

New migrations are linted with Squawk, and only the ones the branch adds.

### Browser tests and production smoke

Playwright specs run against the production build. `affected` maps changed areas to the relevant specs, and the full browser suite runs on the `slow-suites` label and weekly. After every production deploy a smoke run logs in as a real user. If it fails, the workflow restores the previous deploy through the host's API and posts to Slack. Migrations stay applied, and the message says so.

### Golden files

Generated output (exports, documents) is compared against committed golden files and checked by an independent validator, not by the code that produced it.

### Coverage ratchet

Coverage is tracked per file: a file may fall at most 2 percentage points below its baseline, and a new file needs 80 percent. Per file, because "Bun's own threshold would judge every file alike, and scripts that tests run as child processes read as uncovered". Per-workspace floors sit on top and only move up.

### Mutation tests

Each mutation names a file, an exact line, its replacement, the tests that must go red, and the reason. If no test goes red, the test was not checking what it claimed. They run weekly.

```json
{
	"file": "tools/github/src/index.ts",
	"find": "draft: false,",
	"replace": "draft: true,",
	"tests": ["tools/github/test/pr-plan.test.ts"],
	"reason": "applyPrPlan opens every pull request ready for review, never a draft"
}
```

The same idea applies to new tests by hand: break each rule or wiring once, watch exactly one test fail, restore it. Break it by restoring the committed file, never with a `sed` probe, which can survive the restore. And test doubles use `satisfies`, never `as`, because a cast silences a missing property.

### Rule canaries

The checks get tested the same way. Each canary names a check, the finding it must produce, and the mistake to seed into a throwaway worktree. A control run on the unchanged tree must pass clean:

```txt
check: check:strictness
expect: biome-ignore
file: src/lib/canary-suppression.ts
mode: create
---
// biome-ignore lint/suspicious/noExplicitAny: canary
export const loose = (value: any) => value;
```

Canaries run whenever a check, a baseline, or a check config changes, and in the weekly sweep. A new rule ships with its canary.

### AI evals

Every AI agent in a pipeline runs exactly as its pipeline runs it, several times per case. Deterministic checks go first, then a judge model decides against a rubric and against outputs people marked as good or bad. Every Claude skill is evaluated with the skill and without it. Results are committed, and a dashboard shows the trend and how often the judge agrees with people.

Two checks keep evals from falling behind: a skill, agent, or command without an eval case is a lint failure, and a change to the model config, a system prompt, a skill, or a tool description is refused without a matching change to the evals.

## Agent guardrails

This is the part that makes AI-assisted development workable in practice. All of it is Claude Code hooks, and they follow one design rule: a broken hook prints a message and exits 0. A broken hook never blocks.

### Lint on every edit

A `PostToolUse` hook runs Biome and oxlint on every file the agent edits. Findings go back to the agent while the edit is still fresh, instead of at lint time:

```json
"PostToolUse": [
  { "matcher": "Edit|MultiEdit|Write",
    "hooks": [{ "type": "command", "command": "bun .claude/hooks/check-edited.ts", "timeout": 90 }] }
]
```

### Gates before a pull request

`gh pr create` and merges are denied until a clean `affected` stamp and a clean review exist for the exact files. The agent gets this message:

> The work is not checked yet. Opening or merging the pull request is the last step. Run `bun run check:affected` in the foreground with a ten minute timeout, fix what it reports, commit, and try again.

`gh pr create` is also held until the PR body lists every surface the change could touch (process, tests, static checks, UI, CLI, docs, and so on). And `gh pr ready` and `gh pr merge` are held until CodeScene's check on the head commit is green.

### CodeScene at 10

That last gate is the one the title is about: new and changed code merges only at code health 10. The agent works through the CodeScene MCP server in a loop:

1. After each edit, review the file and fix it until it scores 10.
2. Before each commit, run the pre-commit safeguard.
3. Before opening a PR, check the whole change set against `main`.
4. After the push, read CodeScene's inline comments, fix, push again, until the check is green.

It never suppresses a finding, and never trades a lint finding for a CodeScene one.

### Fresh review

A change in the riskiest tier (database, auth, money, or the checks themselves) or of 150 lines or more gets reviewed by Claude Opus in a headless session with none of the author's context. Pull requests are capped at 4,000 lines. The reviewer prompt keeps it honest:

> Report a finding only when you can name a concrete input or state that makes the code wrong. Do not report style, naming, taste, or anything a linter already checks. An empty list is the right answer for a correct change.

Findings follow a schema (`file`, `line`, `summary`, `failure`, `fix`). Later rounds see earlier findings and raise one again only when its fix is wrong or incomplete.

### Instructions where they apply

Claude Code loads a folder's `CLAUDE.md` only when it reads a file there, so writing a new file loads nothing. A hook denies the first edit in a folder once, with the governing instruction files attached. The retry goes through.

### Lessons

When the agent makes a mistake and gets corrected, the fix should not live only in that session. A `Stop` hook asks the agent to write a lesson before it finishes.

Lessons are scoped to paths. They load when the agent reads or edits a file they cover, or when the prompt matches one of their keywords, not all at session start. The format is enforced, at most 40 per file:

```md
- 2026-10-01: Run `bun run typecheck`, `bun run lint` and `bun run test` as separate commands, each to its own log, and grep the test log for `(fail)`.
  Why: one `bun run check` spun 40 minutes on a hung build, a `tail` lost the failing names, and bare `bun test` failed at Bun's 5 s.
```

Lesson files merge with `merge=union`, so two branches adding lessons never conflict, and a rule flags near duplicates after every merge.

Lessons are meant to disappear. When a check, a test, or the code comes to cover one, it gets deleted. A lesson that keeps coming back moves into a check, a test, or a `CLAUDE.md`.

The quality gate runs whether a human or a model wrote the code. The linter does not know the difference and does not care.

## What is next

9.67 out of 10. The goal is 10.

New and changed code already merges only at code health 10, and an existing file the agent touches must not get worse. So every change moves the score one way: up.
