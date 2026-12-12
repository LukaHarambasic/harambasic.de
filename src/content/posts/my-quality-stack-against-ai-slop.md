---
title: My quality stack against AI slop
description: 'All the static checks, linters, test guards, ratchets and agent hooks I put into my TypeScript repos to keep AI slop out, merged from two projects into one list.'
image: TODO
published: 2026-12-10
updated: 2026-12-10
tags:
  - Development
tldr: 'I put a lot of static checks into my repos to keep AI slop out. When one of them finally got measured, it scored 9.67 out of 10. I guessed 3.4. This is the full list from two TypeScript projects merged into one setup: strict TypeScript, Biome plus type-aware linting, architecture rules, dead code and duplication detection, secret and CI scanning, custom pattern rules, per-file ratchets, test guards and agent guardrails. Jump to <a href="#the-stack-at-a-glance">the overview</a> if you''re only interested in the list without the bla bla.'
---

When I built the company brain for [ChronosHub](/experience/chronoshub), an internal tool, I tried to put in as many static checks as possible from day one, and a wide variety of them. The main reason: keeping the amount of AI slop down. I've been doing the same in my other projects for a while. But to be honest, I never actually measured if any of it works.

Then we ran [CodeScene](https://codescene.com), a code health tool, on it for the first time. Before the results came in, I told a colleague I'd guess it lands somewhere around 3.4 out of 10.

It came back with 9.67. I was kind of fascinated that it really paid off.

That's why I pulled everything from this project and from another personal one together into one cohesive list. Both grew separately, so neither of them runs every piece yet. Where they made different choices, I took the stricter one.

A quick heads-up before we start: this first part is for humans. It's about what the stack is and how everything hangs together. After that it's basically a list of things, which honestly isn't that interesting to read from top to bottom. But it should do a good job for your agents, and for my future agents the next time I set up a repo.

It's mainly for JavaScript and TypeScript projects. Both are full stack: one is built with TanStack and a Postgres database, the other with Vue and a small service next to it.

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

Everything starts with one script that owns the full list of checks. If your CI can run something your laptop can't, or the other way around, you'll get surprises. So git hooks, CI and the agent all call the same `quality.ts`, just with a different mode:

| Mode       | Called by       | Runs                                                                                            |
| ---------- | --------------- | ----------------------------------------------------------------------------------------------- |
| `staged`   | pre-commit hook | `git diff --cached --check`, text files, workflows, the strictness guard, Biome on staged files |
| `push`     | pre-push hook   | text files, workflows, strictness, risk tiers, changelog entries, doc references                |
| `affected` | the agent, CI   | only the checks the changed paths map to                                                        |
| `pr`       | CI              | Biome and TypeScript over the whole repo, then every `affected` step                            |
| `static`   | CI, by hand     | every static check, in parallel, with one summary table and a finding count per tool            |
| `build`    | CI              | the build, the CSP nonce in the output, the app shell size                                      |
| `full`     | weekly          | all of the above, plus coverage, golden-file suites, and rule canaries                          |

The git hooks are just one line each:

```sh
bun run check:staged   # pre-commit
bun run check:push     # pre-push
```

`affected` is the most practical one, it maps changed paths to checks:

```ts
if (matches(/^db\/migrations\//)) run('migration lint', ['bun', 'run', 'check:migrations']);
if (matches(/^(src\/lib\/ai|evals)\//))
	run('AI changes ship evals', ['bun', 'run', 'check:ai-evals']);
if (matches(/\.(ts|tsx)$|^(package\.json|bun\.lock|tsconfig.*\.json)/))
	run('TypeScript', ['bun', 'run', 'typecheck']);
```

A passing `affected` run writes a stamp for the exact files it checked. The agent can't open a pull request without that stamp (more on that in [agent guardrails](#agent-guardrails)).

The slow and expensive stuff runs on a label or a schedule:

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

One small CI detail: only a PR's superseded run gets cancelled. A run on `main` has to finish, because a cancelled one once left a merged commit unchecked.

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

From here on it's the reference part, one section per item from the list above. Every section starts with the tools, followed by the config and why it's set up like this.

## Strict type checking

> Tools: TypeScript 7 (`tsc --noEmit`), vue-tsc

TypeScript runs over the whole repo with every strict flag on:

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

`skipLibCheck` stays on, the checks are for your code and not for `node_modules`.

`noUncheckedIndexedAccess` is probably the one that catches the most real bugs. You can't write `arr[i].name` without handling the case where `arr[i]` is undefined. It's annoying at first, but it becomes second nature quite fast.

`erasableSyntaxOnly` has a practical reason: Node's type stripping can run every file as it is.

One gotcha bit me here. TypeScript's globs skip dot folders, so the agent hooks in `.claude/` were never type checked. Framework files like `.vue` need their own checker project as well. And as Bun runs TypeScript without checking it, the mistake stays invisible. Now a check fails for every `.ts`, `.mts` or `.vue` file no typecheck project includes.

If it compiles, the types hold.

## Static analysis

> Tools: Biome, oxlint

Two linters running in parallel: Biome for formatting and most rules, oxlint for the rules that need the compiler's real types.

### Biome

Biome runs with the `all` preset and `--error-on-warnings`, which means every rule of every group is an error:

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

With `all` you'll switch rules off, there's no way around it. But every one of them gets a reason in the config, and they fall into four categories:

1. **They contradict the platform.** `noNodejsModules`, `noProcessGlobal`, and `noConsole` make no sense in a repo full of Node and Bun CLIs.
2. **Another tool owns the check with better information.** Type-aware rules go to oxlint, unresolved imports to TypeScript and knip, `noSecrets` to secretlint.
3. **They contradict a stricter rule.** `useLiteralKeys` fights `noPropertyAccessFromIndexSignature`. `useDefaultSwitchClause` fights `switch-exhaustiveness-check`.
4. **Pure style with no checkable benefit.** `noTernary`, `noMagicNumbers`, `useExplicitType`, and friends.

That's what it looks like in the config:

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

A rule you aren't clean on yet isn't switched off either. It goes on the [ratchet](#quality-ratchets), which counts its hits per file and only lets them go down.

License checking is on as well. Direct dependencies need an SPDX license and copyleft ones are refused:

```jsonc
// Direct dependencies must carry an SPDX licence; copyleft ones are refused outright.
"noUntrustedLicenses": {
  "level": "error",
  "options": { "deny": ["AGPL-3.0-only", "GPL-3.0-only", "LGPL-3.0-only", "SSPL-1.0" /* and the -or-later variants */] }
}
```

Complexity limits are on too: cognitive complexity, lines per function, lines per file and parameter count.

For rules no generic linter knows about, Biome supports custom GritQL plugins, scoped by path. A route can't set its own heading or page width ("Width is a layout concern"). And there's no raw HTML element anywhere in the app, everything goes through the design system:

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

oxlint runs next to Biome with `typeAware` on. It uses tsgolint, so the rules see TypeScript 7's real types and not inferred ones:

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

On top of the categories I added the strict opt-in rules: `typescript/strict-boolean-expressions` (only nullable objects may be used as a condition), `typescript/switch-exhaustiveness-check` (a `default` doesn't count as exhaustive for a union), `typescript/consistent-type-assertions` (no object literal assertions), `typescript/promise-function-async`, `typescript/use-unknown-in-catch-callback-variable`, `import/no-cycle`, `import/no-commonjs`, `promise/catch-or-return`, `promise/prefer-await-to-then`, and `promise/no-nesting`.

The rules that are off have reasons here as well. Size and complexity rules are off because Biome owns them, so each finding is only counted once. `prefer-readonly-parameter-types` is off because it flags every library type.

## Architecture enforcement

> Tools: dependency-cruiser

dependency-cruiser encodes the structure with forbidden-import rules. Every one is an `error` and every one has a comment that tells you what to do instead. Here's a selection:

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

And two of them in full:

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

Known violations live in a baseline file. Every new violation fails, existing ones can only shrink.

In a monorepo of tools and feature areas there's one more boundary: shared tools never import feature code.

The import graph also drives scoping. Slow suites follow the import graph of their entry points, so CI only runs them when a file they actually reach changed.

## Dead code detection

> Tools: knip, sherif

knip with every issue type set to error:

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

`includeEntryExports: true` means nothing gets a free pass just because it's in an entry file. Entry points knip can't infer, e.g. files a loader reads by path, are listed explicitly per workspace.

knip counts test files as users, so code only tests reach looks alive. A second pass in production mode finds exactly that, with its own per-file baseline. And from the other side, every public export has to be referenced by a test.

In a monorepo, **sherif** catches manifest drift: mismatched versions across workspaces, unordered dependencies and packages without a manifest.

## Duplication detection

> Tools: jscpd

jscpd, as strict as it gets:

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

Existing clones are counted per file pair in the baseline. Each pair is keyed by both paths plus a hash of the normalized fragment, so a new copy in an existing pair fails as well. The message tells you what to do: extract the shared code instead.

And make sure jscpd doesn't quietly scan nothing. `failOnEmpty` is one half. The other half is a canary that removes the `maxLines` setting and expects the check to fail on a 2,900-line file, which jscpd's default limit would skip without saying a word.

## Secret and CI security

> Tools: secretlint, gitleaks, actionlint, zizmor, bun audit

**Secrets.** secretlint with nothing but the recommended preset, running over every file `git ls-files` lists. In CI gitleaks runs as a second scanner, downloaded and checked against its SHA-256. Its allowlists match literal values, never paths, and each one explains why:

```toml
# Every allowlist here matches on content, never on a path. gitleaks honours a
# `paths` entry on its own even under `condition = "AND"`, so a path scoped
# allowlist quietly exempts every secret a file gains later.
```

**Workflow audits.** actionlint and zizmor run as official release binaries, fetched and checksum-verified by the quality script, because "no npm package of either is trustworthy". Locally zizmor runs with `--offline --persona=pedantic`, its online audits (impostor commits, known-vulnerable actions, ref confusion) run in CI with the read-only job token. Exactly one audit is disabled, with a reason of course:

```yaml
rules:
  # actionlint 1.7.12 does not parse the "$/" self-repository syntax yet, so the fix this audit
  # asks for would break the actionlint half of the same check. Nothing else is disabled.
  self-repository:
    disable: true
```

**Workflow rules.** On top of the audits a custom rule checks every workflow: each `uses:` pinned to a 40-character commit SHA with a version comment, top-level `permissions`, a `timeout-minutes` on every job, and `run:` steps that are single commands with no shell operators and no `${{ }}` (values go through `env:`). Workflow files follow a `<prefix>-<what>.yml` naming scheme and `name:` equals the file name. I'm a big fan of conventions. A job that passes looks like this:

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

**Dependencies.** A weekly `bun audit --audit-level=high`, only an advisory in a production dependency fails the job.

## Custom pattern rules

> Tools: custom scripts on the TypeScript AST

This is where the project-specific discipline lives. Standard linters don't know your domain, pattern rules do. Each one was added after a real incident or a close call, and each one tells you what to do instead. Here's a selection:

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

Most rules match on the TypeScript AST, not on text. Each one has a hint for the fix and its own per-file ratchet. But even a text rule is quite small:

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

Next to the pattern rules there are **repo rules**: the rules from your `CLAUDE.md` no off-the-shelf tool knows about.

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

Each env manifest entry also says how to get the value, and `bun run preflight <task>` prints exactly that if it's missing:

```json
{
	"name": "EXAMPLE_API_KEY",
	"secret": true,
	"tasks": ["site-build", "sync-tickets"],
	"howToGet": "Settings, Security, API: a key with read access.",
	"check": "example"
}
```

The 200-character line limit for instruction files has a nice reason too: "one sentence or clause per line, so two branches that edit a file touch different lines and merge cleanly".

## Quality ratchets

> Tools: `quality-baseline.json` and a few more baseline files

This is the thing that ties everything together. A count that's bad today gets a per-file baseline, and it can only move in one direction.

`quality-baseline.json` holds, per file: line coverage, suppressions (`biome-ignore`, `@ts-expect-error`, `as unknown as`, `as never`), hits of lint rules not yet at error, and lines in files already over the length limit, which may not grow by a single line. Next to it: clone pairs, pattern rule hits, test-only exports, public exports without a test, skills without an eval, stale doc references, the known architecture violations, the gzipped app shell size, and a latency benchmark.

The ratchet fails in both directions:

> Above the baseline fails (fix the code instead), below it fails too until `bun run repo-rules --update-baseline` locks the lower count in.

Up means a regression. Down means "record your improvement", so every quality change shows up in the review.

It also doesn't trust a partial count:

```ts
if ((report.summary.diagnosticsNotPrinted ?? 0) > 0) {
	throw new Error(
		`Biome held back ${report.summary.diagnosticsNotPrinted} diagnostic(s), so the counts are incomplete.`
	);
}
```

Suppressions have a fixed format, always with a reason:

```ts
// biome-ignore lint/<group>/<rule>: <reason>
// oxlint-disable-next-line <plugin>/<rule> -- <reason>
// @ts-expect-error <reason>          (only tests that feed deliberately invalid input)
```

### Strictness guard

And there's one more check that guards the checks. It diffs the change against the base branch and fails on everything that makes a check easier. New suppressions are refused right away: `biome-ignore`, `@ts-expect-error`, `@ts-ignore`, `as any`, `as unknown as`, `jscpd:ignore`, coverage ignores, knip tags, and skipped or focused tests. The same goes for loosening workflows, hooks and config:

```ts
{ label: 'failure swallowed', re: /continue-on-error|\|\|\s*true|set \+e|exit 0\b/ },
{ label: 'check flag loosened',
  re: /--(no-verify|passWithNoTests|no-errors-on-unmatched|ignore-known|no-config-hints|include|exclude)\b/ },
{ label: 'step disabled', re: /\bif:\s*(false|\$\{\{\s*false\s*\}\})/ },
{ label: 'compiler option disabled', re: /"\w+"\s*:\s*false/ },
```

It also compares every config structurally: a tsconfig flag turned off, a Biome rule group lowered or a plugin dropped, a jscpd limit raised, a knip issue type no longer reported, a dependency rule removed or lowered, a coverage threshold lowered, a test retry raised, a check script removed, a baseline grown.

You can't quietly make the checks easier.

## Test quality guards

> Tools: Bun test, Vitest, pgTAP, Squawk, Playwright, vitest-evals, `claude plugin eval`

### A preload guard on every test

`bunfig.toml` preloads one file into every test run, which sets up four guards:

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

The first guard is the most important one. A test that passes without asserting anything is a passing lie, and they sneak in more often than you'd expect. Tests also run without any `.env` file and with every API key forced empty.

### Timezone run

`bun test` pins `TZ=UTC` and `bun run test:tz` runs the whole suite again in `Europe/Copenhagen`. Every test with a wrong timezone assumption shows up in the second run. And the rule for new tests: to prove code picks its own zone, spawn it with a `TZ` that's neither and assert the offset took effect.

### Database tests

pgTAP files run against a fresh database, built from the branch's migrations. One sweep holds the security invariants:

```sql
SELECT is_empty( ... tables without RLS ... );
SELECT is_empty( ... tables with RLS but no policy and a client grant ... );
SELECT is_empty( ... SECURITY DEFINER functions not in the allowlist ... );
SELECT is_empty( ... SECURITY DEFINER functions without a pinned search_path ... );
```

New migrations are linted with Squawk, but only the ones the branch adds.

### Browser tests and production smoke

Playwright specs run against the production build. `affected` maps changed areas to the relevant specs, the full browser suite runs with the `slow-suites` label and weekly. After every production deploy a smoke run logs in as a real user. If it fails, the workflow restores the previous deploy through the host's API and posts to Slack. Migrations stay applied, and the message says so.

### Golden files

Generated output (e.g. exports or documents) is compared against committed golden files and checked by an independent validator, not by the code that produced it.

### Coverage ratchet

Coverage is tracked per file. A file can drop at most 2 percentage points below its baseline and a new file needs 80 percent. Why per file? Because "Bun's own threshold would judge every file alike, and scripts that tests run as child processes read as uncovered". Per-workspace floors sit on top and only go up.

### Mutation tests

Each mutation names a file, an exact line, its replacement, the tests that have to go red and the reason. If no test goes red, the test wasn't checking what it claimed to. They run weekly.

```json
{
	"file": "tools/github/src/index.ts",
	"find": "draft: false,",
	"replace": "draft: true,",
	"tests": ["tools/github/test/pr-plan.test.ts"],
	"reason": "applyPrPlan opens every pull request ready for review, never a draft"
}
```

The same idea applies when writing new tests by hand: break each rule or wiring once, watch exactly one test fail, restore it. Break it by restoring the committed file, never with a `sed` probe, which can survive the restore. Oh, and test doubles use `satisfies`, never `as`, because a cast silences a missing property.

### Rule canaries

The checks themselves get tested the same way. Each canary names a check, the finding it has to produce and the mistake to seed into a throwaway worktree. A control run on the unchanged tree has to pass clean:

```txt
check: check:strictness
expect: biome-ignore
file: src/lib/canary-suppression.ts
mode: create
---
// biome-ignore lint/suspicious/noExplicitAny: canary
export const loose = (value: any) => value;
```

Canaries run whenever a check, a baseline or a check config changes, and in the weekly sweep. A new rule ships with its canary.

### AI evals

Every AI agent in a pipeline runs exactly like its pipeline runs it, several times per case. Deterministic checks go first, then a judge model decides against a rubric and against outputs people marked as good or bad. Every Claude skill is evaluated with and without the skill. Results are committed and a dashboard shows the trend and how often the judge agrees with people.

Two checks make sure evals don't fall behind: a skill, agent or command without an eval case is a lint failure, and a change to the model config, a system prompt, a skill or a tool description is refused without a matching change to the evals.

## Agent guardrails

> Tools: Claude Code hooks, the code health tool's MCP server

This is the part that makes AI-assisted development actually work in practice. All of it is Claude Code hooks, following one design rule: a broken hook prints a message and exits 0. A broken hook never blocks.

### Lint on every edit

A `PostToolUse` hook runs Biome and oxlint on every file the agent edits. The findings go back to the agent while the edit is still fresh, not at lint time:

```json
"PostToolUse": [
  { "matcher": "Edit|MultiEdit|Write",
    "hooks": [{ "type": "command", "command": "bun .claude/hooks/check-edited.ts", "timeout": 90 }] }
]
```

### Gates before a pull request

`gh pr create` and merges are denied until a clean `affected` stamp and a clean review exist for the exact files. The agent gets this message:

> The work is not checked yet. Opening or merging the pull request is the last step. Run `bun run check:affected` in the foreground with a ten minute timeout, fix what it reports, commit, and try again.

`gh pr create` is also held until the PR body lists every surface the change could touch (e.g. process, tests, static checks, UI, CLI, docs). And `gh pr ready` and `gh pr merge` are held until the code health check on the head commit is green. New and changed code only merges at code health 10: the agent checks each edited file through the tool's MCP server, and after a push it works through the inline comments until the check passes. It never suppresses a finding and never trades a lint finding for a code health one.

### Fresh review

A change in the riskiest tier (database, auth, money or the checks themselves) or with 150 lines or more gets reviewed by Claude Opus in a headless session, without any of the author's context. Pull requests are capped at 4,000 lines. The reviewer prompt keeps it honest:

> Report a finding only when you can name a concrete input or state that makes the code wrong. Do not report style, naming, taste, or anything a linter already checks. An empty list is the right answer for a correct change.

Findings follow a schema (`file`, `line`, `summary`, `failure`, `fix`). Later rounds see earlier findings and only raise one again if its fix is wrong or incomplete.

### Instructions where they apply

Claude Code only loads a folder's `CLAUDE.md` when it reads a file there, so writing a new file loads nothing. A hook denies the first edit in a folder once, with the governing instruction files attached. The retry goes through.

### Lessons

When the agent makes a mistake and gets corrected, the fix shouldn't only live in that session. A `Stop` hook asks the agent to write a lesson before it finishes.

Lessons are scoped to paths. They load when the agent reads or edits a file they cover or when the prompt matches one of their keywords, not all at once at session start. The format is enforced, with at most 40 per file:

```md
- 2026-10-01: Run `bun run typecheck`, `bun run lint` and `bun run test` as separate commands, each to its own log, and grep the test log for `(fail)`.
  Why: one `bun run check` spun 40 minutes on a hung build, a `tail` lost the failing names, and bare `bun test` failed at Bun's 5 s.
```

Lesson files merge with `merge=union`, so two branches adding lessons never conflict, and a rule flags near duplicates after every merge.

Lessons are meant to disappear. When a check, a test or the code itself covers one, it gets deleted. A lesson that keeps coming back moves into a check, a test or a `CLAUDE.md`.

The quality gate runs no matter if a human or a model wrote the code. The linter doesn't know the difference and doesn't care.

## Closing thoughts

To be honest, I didn't expect all these checks to add up to a score like this. But it shows that the effort is worth it, especially when agents write a big part of the code.

The list keeps growing. Most of the custom rules exist because something went wrong once, by a person or an agent, and each new one ships with a canary that proves it catches that mistake. The next repo I set up starts with all of it from day one.

If you have a check I'm missing, let me know ([E-Mail](mailto:hi@harambasic.de)). 🙂
