# 05 — Development Workflow (TDD + quality/security gate)

Status: **Decided.** How engyos itself is built: test-first, behind a
standing quality/security gate, on every change. It is pluvian's
`07-development-workflow.md` applied to this repo, item by item, and it
is written from an inventory of pluvian's *actual* configuration files
(2026-12-01), not from pluvian's prose. Where the two disagree, this
document says so (§"Where pluvian's doc and config disagree") and copies
the config, because the config is what is enforced.

## The principle: symmetry

Two enforcement surfaces run the **same tools with the same flags**, so
local and CI never disagree:

1. **Dev-time, via three read-only subagents** (§"Dev-time subagents"),
   launched in parallel inside the agent loop.
2. **CI, via GitHub Actions** (§"CI layout"), the authoritative gate.

A check that could not run is **not green**. There is no third state that
counts as a pass: the subagents report `INCOMPLETE` for it, and CI simply
fails. This is the rule the engine applies to the world it scans
(`03-sources-and-checks.md` §"Three outcomes"), turned on engyos itself.

Quality gates are agent-driven, not hook-driven. A Git hook may generate
session state; it never stands in for the gate.

## TDD is mandatory

engyos is developed **test-first**, red → green → refactor, without
exception:

1. **Red**: write a failing test that expresses the next small behavior.
   It must fail for the right reason (an assertion, not a missing import).
2. **Green**: the minimum production code to make it pass.
3. **Refactor**: improve with the test green; re-run to confirm.

No production code exists before a failing test does. "A feature" is
small: each pipeline stage, each `CheckKind` evaluator, each `Result`
combinator, each `EngineError` renderer, each edge of `scopes()`, gets its
test first.

### Why TDD fits this codebase specifically

The architecture in `03` makes the payoff immediate:

- Every pipeline stage is a total function returning a `Result`; a unit
  test is input in, assert on the returned `Result` out. **No mocking.**
- `evaluate` is total and consumes the `Observed` model, so it is tested
  against hand-built observations with no file parsing involved.
- Each `sources/` adapter is the one place that touches real files, so
  its tests are where the fixture files live.
- The version-mismatch path (`enforceVersion`, exit 2, unskippable) has
  its own explicit test. It is the first thing every run does, and the one
  thing a developer must never be able to skip silently.

### Two rules carried from pluvian's engine-dev skill

- **Fixtures first.** Every new `CheckKind`, `ReasonKind` or
  `CredentialKind` ships a violating and a passing fixture *project*,
  written as the red step, before the evaluator exists.
- **The third outcome is tested as an outcome.** A test that produces a
  `couldNotEvaluate` entry asserts on that entry. It never asserts a
  pass, and never an `Err`.

## Test layers

| Layer | Tool | What it covers | Gate |
|---|---|---|---|
| Unit | Vitest | `result/`, `registry/` (validation accumulation), `sources/` normalize, `engine/` evaluators, `version/` enforcement, `report/` rendering including the exhaustive `EngineError` switch | any failure blocks |
| Integration | Vitest, end-to-end | build the CLI and run `check` against fixture projects: violations, exit codes `0`/`1`/`2`, `--format json` shape | any failure blocks |
| Coverage | `@vitest/coverage-v8` | a floor over the correctness-critical core, never the goal | below threshold blocks |
| Mutation | Stryker (Vitest runner) | the evaluator core | dev-only, human-reviewed |
| Fixtures | literal files | one violating and one passing fixture project per check | ships with the check |

**Fixtures are literal, not generated.** A fixture project is a small
directory with an `engyos.json`, a `.engyos/registry.ts`, and the source
files the check reads (`.github/workflows/*.yml`, MCP configs, `.env`
files). Because they double as documentation of exactly what each check
matches, they are written by hand and committed. The canonical pair
`violating-project` / `clean-project` is asserted end-to-end in the
integration layer.

**Fake credentials in fixtures are fake, and allowlisted.** engyos
fixtures will contain strings that look like keys under credential-like
names; that is what `Via.Literal` is for. They are allowlisted by path in
`.gitleaks.toml`, pluvian's pattern for its own fake-secret fixtures, so
the secrets gate stays meaningful everywhere else.

### Coverage thresholds

pluvian's floor, copied: lines **80**, functions **80**, branches **75**,
statements **80**, on the v8 provider. Excluded from the floor: test files
and `src/cli/main.ts` (the thin entry point). Coverage is a floor to catch
untested paths; a green number with weak assertions still fails review.

### Mutation testing

Stryker with the Vitest runner, `coverageAnalysis: perTest`, scoped to
`src/engine/` (the evaluators), run with `npm run mutation`. It is
**dev-only and not a CI block**, and it has no score threshold in pluvian;
a human reads the result before a release. Any `// Stryker disable`
carries a comment naming the equivalent-mutant reason, as pluvian's
`evaluate.ts` does.

## The gate

Every change runs all of this. Versions are pluvian's at the time of the
inventory; Renovate moves them.

| Check | Tool | Where configured | Dev subagent | CI job | Gate rule |
|---|---|---|---|---|---|
| Types | TypeScript 5.x, `tsc --noEmit`, strict | `packages/cli/tsconfig.json` | `code-quality` | `test` | any error blocks |
| Lint | ESLint + typescript-eslint (recommended) | `packages/cli/eslint.config.js` | `code-quality` | `test` | any error blocks |
| Format | Prettier `--check` | `.prettierrc.json`: `semi: false`, `singleQuote`, `trailingComma: all`, `printWidth: 80` | `code-quality` | `test` | drift blocks |
| Unit + integration | Vitest | `vitest.config.ts` | `test-runner` | `test` | any failure blocks |
| Coverage | `@vitest/coverage-v8` | `vitest.config.ts` | `test-runner` | `test` | below floor blocks |
| SAST | Semgrep, raw CLI, `--config auto --error` | no repo rules file | `security-scan` | `semgrep` | findings block |
| Semantic SAST | CodeQL, `javascript-typescript`, `security-and-quality` | `codeql.yml` | none (CI only) | `analyze` | findings land in the Security tab and on the PR |
| Secrets | gitleaks, checksum-pinned binary | `.gitleaks.toml` | `security-scan` (best effort) | `gitleaks` | any finding blocks |
| Dependencies | `npm audit --audit-level=high` | the flag is the gate | `security-scan` | `audit` | high or critical blocks |
| Updates | Renovate | `renovate.json` | n/a | bot | majors need dashboard approval |
| Line endings | `.gitattributes` | `* text=auto eol=lf` | n/a | implicit | the Prettier gate expects LF regardless of `core.autocrlf` |
| Release | `gate` job before `publish` | `release.yml` | n/a | `release` | a tag with a failing check does not ship |

### Semgrep, as pluvian runs it

The raw CLI (`pipx install semgrep`), never the GitHub action, so the
local subagent and the CI job are byte-for-byte the same invocation.
`--config auto` with `--error`. pluvian excludes two `auto` rules that are
false positives for a local file-processing CLI (a path-join traversal rule
and a non-literal-regexp rule; its dynamic regexes are escape-verified in
source). engyos re-evaluates its own exclusion list on the first run and
documents **each** exclusion with its reason in `ci.yml`. An exclusion
without a reason is a finding.

### CodeQL, live since the repo went public

On the free plan, code scanning is unavailable for private repositories
(the same limitation erkos-dev hit), so the repo was made public on
2026-12-01, ahead of the first publish. `codeql.yml` is committed from
day one with its schedule (every push to `main`, every PR, a weekly cron,
`workflow_dispatch`). There is nothing to scan until code exists.

### Secrets scanning

A gitleaks binary pinned by version **and sha256**, downloaded in the job,
run over the full history (`fetch-depth: 0`) with
`detect --source . --config .gitleaks.toml --redact --verbose`. The
checksum is maintained by hand; Renovate cannot bump it. pluvian moved to
the raw binary because `gitleaks-action` demands a per-organization
license once a repository sits under an org.

### Dependency audits

`npm audit --audit-level=high` is the gate; a **bare** `npm audit` is run
periodically, because a level floor lets moderates linger in dev-only
chains. When audit says "fix available" and `npm audit fix` says "up to
date", suspect a transitive dependency pinned exactly by its parent. The
fix is a scoped `overrides` entry in `package.json`, verified with
`npm ls <pkg>`. Never `--force` a chain whose advisory range has no fixed
release; wait for upstream.

### Doc freshness, when there is something generated

pluvian commits a generated rule catalog and fails CI when regeneration
differs (`gen-docs && git diff --exit-code`). engyos copies the pattern,
not the target: the first time a document is generated from code (a check
or vocabulary reference), that document is committed and gated the same
way. Generated docs are committed, never gitignored.

## CI layout

```yaml
# .github/workflows/ci.yml (abridged; shape copied from pluvian)
name: ci
on:
  push: { branches: [main] }        # NOT on tags: release.yml owns those
  pull_request:
  workflow_dispatch: {}             # manual fallback when GitHub drops a push event
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  test:     { runs-on: ubuntu-latest, working-directory: packages/cli,   # Node 26, npm install
               steps: [typecheck, lint, format:check, test, test:integration, coverage] }
  audit:    { runs-on: ubuntu-latest, steps: [npm install, npm audit --audit-level=high] }
  semgrep:  { runs-on: ubuntu-latest, steps: [pipx install semgrep, semgrep scan --config auto --error packages/cli/src] }
  gitleaks: { runs-on: ubuntu-latest, steps: [checkout (fetch-depth 0), pinned binary + sha256sum --check, gitleaks detect] }
```

- **Node 26** everywhere in CI; `engines.node >= 18` in the package.
- **`npm install`, never `npm ci`.** The test toolchain (vitest → vite →
  rolldown) ships platform-specific optional native bindings whose
  transitive resolution differs between the machine that wrote the
  lockfile and the Linux runner, and `npm ci` rejects an otherwise valid
  lock. The lockfile stays committed and stays the source of truth.
- **No `vscode` job.** engyos has no extension. If one ever exists, it
  inherits pluvian's `vscode` job including the extracted-VSIX smoke run.
- **No audit step in a job that a no-fix advisory chain would block**,
  until that chain is clean. pluvian's `vscode` job is the precedent.
- **`release.yml`**: a `gate` job that mirrors `test` in full, then
  `publish` with `needs: [gate]`, `permissions: { contents: read,
  id-token: write }` and **no `environment:` pin** (the simplest npm
  Trusted-Publisher match), on Node 26 (npm ≥ 11.5.1; on Node 20 the OIDC
  exchange fails silently into an anonymous PUT). Publishing runs
  `npm publish --access public --provenance`. Trusted publishing means
  **no stored `NPM_TOKEN`**. Trusted Publisher settings on npmjs.com:
  owner `erkos-hq`, repo `engyos`, workflow `release.yml`. A mismatch
  surfaces only at publish time, as `ENEEDAUTH`.
- **Security scans are not re-run on tags.** A tag points at an
  already-merged, already-scanned commit.
- **Required checks are a ruleset, GitHub-side**, not a file. The repo
  went public on 2026-12-01, which unlocked rulesets (they are unavailable
  for private repositories on the free plan). Two exist from that day,
  mirroring pluvian's to the letter: `require-ci-on-main` on
  `refs/heads/main` (no deletion, linear history) and
  `protect-release-tags` on `refs/tags/v*` (no deletion, no re-pointing),
  neither with a bypass actor. Merging is squash-only and the head branch
  is deleted on merge. The status checks `test`, `audit`, `semgrep`,
  `gitleaks` join `require-ci-on-main` the day CI lands, with the strict
  up-to-date policy pluvian uses (`vscode` is the one check engyos does
  not have: no extension). Until then the gate is by convention: nothing
  merges with a red job, and a push straight to `main` is the known
  bypass (pluvian's LESSONS record eight bypassed violations from one
  such push).

## Renovate

`renovate.json` copied from pluvian, from the file and not from its
docs (the file has no schedule; "weekly" in pluvian's `07` is not in the
config):

- `config:recommended`, `:semanticCommitsDisabled`, `prConcurrentLimit: 10`.
- Three groups, each with a conventional-commit prefix: production
  dependencies of `packages/cli` (`deps:`), dev dependencies (`deps:`),
  and `github-actions` bumps (`ci:`).
- **Majors behind dashboard approval**: they wait in the Dependency
  Dashboard issue until a human approves them.
- The TypeScript major blocked until typescript-eslint supports it
  (TS 7 ships no compiler API).
- Vulnerability alerts labelled `security`.

The Renovate app is installed on the `erkos-hq` org for **all
repositories** since 2026-12-01. That install mode defaults to **Silent**
on the Mend side (`dryRun=lookup`: the repo is checked, but no PRs and no
issues are delivered), so "Dependency Updates (Renovate)" must be set to
active for this repo, or org-wide, before the scaffold PR merges. The
proof is the "Dependency Dashboard" issue appearing.
Run cadence lives in the app's settings, not in the file. The file ships
in the same PR as the first `package.json`, so no onboarding PR is
opened. Renovate, never Dependabot.

## Dev-time subagents

Three read-only reporters, launched **in one message, in parallel**, after
a change and before it is considered done:

| Subagent | Runs | Reports |
|---|---|---|
| `test-runner` | `npm test`, `npm run test:integration`, `npm run coverage` | `VERDICT: PASS` or `FAIL`, with `file:line` per failure |
| `code-quality` | `npm run typecheck`, `npm run lint`, `npm run format:check`, plus the project flags below | same |
| `security-scan` | the exact `ci.yml` Semgrep flags, `gitleaks detect`, `npm audit --audit-level=high` | `VERDICT: PASS`, `FAIL`, or `INCOMPLETE` |

Rules for the orchestrating agent:

- A subagent that could **not run** a check reports it as `FAIL` or
  `INCOMPLETE`. Never a pass. "Not installed on this machine" is written
  down as such, not skipped.
- Secrets findings are always `FAIL`, whatever their severity heuristic.
- The subagents surface findings; the main agent applies fixes and re-runs
  the affected subagent. Reporters never edit.
- Nothing is complete until all three return `PASS`, or a deviation is
  stated explicitly to the user.

`code-quality` also checks what no tool in the toolchain catches yet, the
project flags pluvian maintains: bare strings for domain values in
`registry/` or `vocabulary/`; a hardcoded `@latest` anywhere in code,
script, doc or example; non-portable Node (string-concatenated path
separators, shell globbing); a native runtime dependency in shipped code
(dev tooling may be native, the published package may not).

Location is the harness's agent directory. pluvian keeps them in
`.claude/agents/`; engyos is developed in ZCode, whose agents live in
`.zcode/agents/`. Port the three files, adjust the commands, keep the
verdict protocol. One trap in the source: pluvian's `code-quality`
frontmatter names `eslint-plugin-security`, which is neither installed nor
configured. Do not copy the name.

## Skills to port

Before engine code exists, three skills exist, ported from pluvian's:

- **`engyos-engine-dev`** (from `pluvian-engine-dev`): the TDD mandates
  above, the ROP rules from `03`, the fixture-first rule, and the
  instruction to launch the three subagents in parallel.
- **`engyos-registry-authoring`** (from `pluvian-spec-authoring`), the
  consumer-side discipline: no bare strings, ever, for a domain value
  (`CredentialKind.Key`, not `'key'`); never `.build()`; every vouch
  carries a sponsor and a date; never silence a finding by editing the
  registry around it, fix the registry or the world; extend a target's
  vocabulary with an enum member or a `scopes()` set, never a string.
- **`engyos-release`** (from `pluvian-release`): the release checklist and
  the trusted-publishing gate.

## Definition of Done

A change is done only when **all** hold:

1. Written test-first; red → green → refactor completed.
2. `test-runner`, `code-quality`, and `security-scan` all `PASS` locally.
3. The GitHub Actions gate is green on the branch.
4. Any new `CheckKind`, `ReasonKind` or `CredentialKind` ships its
   violating and passing fixtures.

## What engyos does not copy

- The `vscode` job, the staged VSIX and its smoke test: no extension.
- `check-docs` as a target: nothing is generated yet. The pattern is kept
  (§"Doc freshness").
- pluvian's `qs` override: specific to one of its dependencies. The
  override *pattern* is kept (§"Dependency audits").
- `osv-scanner`: an npm-only repo; `npm audit` covers it. Reconsider if
  the repo becomes polyglot.
- fp-ts: never (E7).

## Where pluvian's doc and config disagree

Recorded, not resolved here. engyos copies the config in every case,
because the config is what runs. The first two are a one-line change when
wanted.

| | pluvian's doc says | pluvian's config does | engyos |
|---|---|---|---|
| Action pinning | digest-pinned actions (`07`) | major tags (`actions/checkout@v7`), bumped by Renovate's `github-actions` manager; `:pinDigests` not enabled | tags + Renovate. `:pinDigests` is the one-line upgrade, and the same logic as "never `@latest`" argues for it |
| Type-aware lint | "our lint gate is type-aware" (DECISIONS, 2026-11-06) | `eslint.config.js` has no `project` or `projectService`; typescript-eslint recommended only | as the config. `tsc --noEmit` strict is the type gate |
| Renovate cadence | "grouped, weekly" with `:pinDigests` (`07`) | `renovate.json` has no schedule and no `:pinDigests`; cadence is the app's installation setting | the file: no schedule in `renovate.json` |
