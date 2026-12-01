# 00 — Architecture Decision Record

Status: **Decided and locked.** engyos inherits pluvian's engine
decision (Node.js / TypeScript, npm, `npx`, pure JS) without re-opening
it, and records here only what is different and why. If you think an
alternative deserves reconsideration, read pluvian's
`docs/specs/00-architecture-decision-record.md` first: its drivers
(adoption friction above all) still hold, and nothing in engyos changes
them.

## Decision

**Engine: Node.js / TypeScript, distributed via npm, run with `npx`,
pure JS. Product shape: a declarative Identity Registry plus a static
engine that verifies what exists as text. engyos never issues
credentials in v1.**

- The registry is `.engyos/registry.ts`, TypeScript written with typed
  builders, loaded at runtime by a pure-JS loader (jiti).
- The engine reads three sources (GitHub Actions workflows, project
  MCP/harness configs, process-environment variable names) and compares
  them with the registry. No network, no credential values, no live IdP.
- Live read-only introspection is phase 2; issuing or brokering is
  phase 3 (`04-phases.md`).
- Package `@erkos/engyos`, one package at `packages/cli`, same layout
  and workflows as pluvian.

## Context

engyos is erkos tool #2: identity governance for AI agents. The seed
(`../ENGYOS.md`) and the one-line decisions (`../DECISIONS.md`,
2026-12-01) record the founding direction: registry first, builder
second. pluvian explicitly carved this product out of its own scope
(pluvian `CLAUDE.md` §6 and `docs/specs/05-future-cloud-layer.md`: "AI
agent authorization / policy engine ... a distinct product"). engyos is
that product, and it claims the narrower v1 slice decided here: registry
plus static engine, no runtime policy decision point.

All four day-one questions are resolved (see `../DECISIONS.md`):
identity binds to a sponsor and a workload, never to a key; engyos is a
static engine; the repo is `packages/cli`; no npm stub.

## What engyos inherits from pluvian, precept by precept

The standing rule for this repo (`../DECISIONS.md`, 2026-12-01): every
precept pluvian uses in its DSL, engine, distribution and workflow
applies to engyos. The tables below are the contract; each spec cites the
rows it implements. A precept is never dropped silently. Changing one is
a new entry in `DECISIONS.md` with the rejected alternative named.

### DSL (pluvian `02-spec-dsl.md`)

| # | Precept | In engyos |
|---|---|---|
| P1 | No bare strings for domain values; every domain concept is an enum. Regular `enum`, not `const enum` (`isolatedModules`); typo-safety is identical | `02-identity-registry.md` §"Design rule" |
| P2 | Layered type safety, ship only what v1 needs: enums and load-time validation always; `ts-pattern .exhaustive()` in the engine once vocabulary grows; branded types and Zod wait for a concrete trigger | `02` §"Type-safety layers" |
| P3 | No `.build()` ceremony; the builder is the object; validation happens once at load | `validate()` on every entity, called by `loadRegistry` |
| P4 | Vocabulary lives in exactly one leaf module; extend by adding an enum member; per-domain modules when one enum becomes soup | `vocabulary/core.ts`, `github.ts`, `npm.ts` |
| P5 | Builder validation is ROP: `Result<T, ValidationError[]>`, accumulates every problem; the loader folds with `combineWithAllErrors` | `02` §"Validation" |
| P6 | Prose-readability check: read the declaration aloud; it must read as a sentence | `02` §"Worked example" |
| P7 | Never a silent pass: "could not evaluate" is a distinct visible outcome; never guess at what cannot be parsed | `03-sources-and-checks.md` §"Three outcomes" |
| P8 | Tuning parameters (numbers, dates) are plain values, not vocabulary | expiry dates, line numbers |
| P9 | Comparison values are enum-backed wherever a closed vocabulary exists | scopes per target |

### Engine (pluvian `06-engine-architecture.md`)

| # | Precept | In engyos |
|---|---|---|
| E1 | Pipeline is ROP: each stage `(input) => Result<Output, EngineError>`; no exceptions across module boundaries | `03` §"The pipeline" |
| E2 | Violations live on the success track; the failure track is operational failures only | `03` §"Rule 1" |
| E3 | Three outcomes in the payload: `violations`, `passed`, `couldNotEvaluate`; never collapse the third | `03` §"Rule 2" |
| E4 | Outer pipeline is a railway; inner loops are folds (accumulating validation, accumulating evaluation) | `03` §"The pipeline" |
| E5 | `evaluate` is total, not a railway step; never wrap total functions in `Result` | `03` §"The pipeline" |
| E6 | `EngineError` is a discriminated union, rendered exhaustively | `03` §"EngineError" |
| E7 | `Result` is hand-rolled, zero dependencies; neverthrow is the valid alternative; not fp-ts | copied from pluvian |
| E8 | Normalized model decouples the engine from the parsers; the hard part lives in one place | `sources/` adapters → `Observed` |
| E9 | `vocabulary/` is the leaf; one evaluator per check kind; fixed dependency direction | `03` §"Module boundaries" |
| E10 | Spec loading through a pure-JS runtime loader (jiti), isolated in one function; load-time validation is the runtime backstop; `tsc --noEmit` on the authored file in CI | `02` §"Loading" |
| E11 | Exit codes keep the states distinguishable: 0 clean, 1 blocking violations, 2 operational error | `03` §"Effects and exit codes" |
| E12 | Stay pure-JS: no native binary in the shipped package | unchanged |

### Distribution (pluvian `03-distribution-and-cli.md`)

| # | Precept | In engyos |
|---|---|---|
| D1 | Never `@latest`; a committed pin file; the engine refuses on mismatch and prints the exact fix, on the `Result` failure track | `engyos.json` |
| D2 | One command to know: `npx @erkos/engyos@<major> check` | unchanged |
| D3 | Cross-platform by construction: `path.join`, normalized separators, CRLF-tolerant, library globbing | unchanged |
| D4 | Terminal default (TTY and `NO_COLOR` honored), JSON with frozen `schemaVersion`; SARIF when an integration needs it | `03` §"Output formats" |
| D5 | `init` is a best-effort guess to be reviewed, and never overwrites | `03` §"init" |
| D6 | `check(...)` exported for embedders, `enforcePin: false` for editors | deferred until an embedder exists |

### Workflow (pluvian `07-development-workflow.md`)

| # | Precept | In engyos |
|---|---|---|
| W1 | TDD, red → green → refactor; no production code before a failing test | `05-development-workflow.md` §"TDD" |
| W2 | Quality/security gate: Vitest with a coverage floor on the core, `tsc --noEmit` strict, ESLint, Prettier, Semgrep, CodeQL, gitleaks, `npm audit`, Renovate | `05` §"The gate", item by item from pluvian's real config |
| W3 | Every check ships a violating and a passing fixture, as literal files | `05` §"Test layers" |
| W4 | "Not run" is "not green"; the same tools locally and in CI | `05` §"Symmetry" |

## What is different, and why

1. **Three input formats, not one.** pluvian parses HCL through one
   adapter. engyos reads workflows (YAML), harness configs (JSON/JSONC)
   and environment variable names. The adapter boundary stays: one
   adapter per `SourceKind`, all producing the same `Observed` model
   (`03` §"Sources").
2. **The static-analysis bet is only half true, and this is measured.**
   See `01-product-overview.md` §"Measured". For CI the bet holds; for a
   local agent it does not: credentials arrive through the process
   environment and the keychain, not through config text. Consequence:
   `couldNotEvaluate` is the main path for local agents, not the
   exception, and every entry carries a typed `ReasonKind`.
3. **No user-authored rules in v1.** pluvian's `rule()` DSL is its
   surface; engyos v1 has built-in checks keyed by `CheckKind`. The
   policy DSL (per-org rules, real escalation against sponsor authority)
   is v1.x and will reuse pluvian's builder shape verbatim.
4. **An inbox.** `init` adopts what it finds as *pending* entries. A
   pending entry is not a vouch (a vouch without a sponsor is invalid by
   construction). The inbox is registry data, reported as a count, on
   neither `Result` track.
5. **Scope vocabulary is per target, and the org extends it without a
   string.** Closed vocabularies (GitHub permissions, npm scopes) are
   enums per module. A target the package does not know is an enum the
   org defines in its own registry with `scopes({ ... })`, used like any
   enum. P1 holds without exception: a string lives only in a vocabulary
   definition.
6. **One source is unavailable in CI by design.** A developer's process
   environment does not exist on a CI runner. That is not an error: it is
   `couldNotEvaluate` with `ReasonKind.SourceUnavailable`, exit 0,
   always printed.

## Why alternatives lost

One line each; the full reasoning is in `../DECISIONS.md`.

- **Issuing authority first** (mint or broker credentials): needs to be
  in the request path, and needs trust the registry has not earned yet.
- **Hybrid v1** (static plus live IdP introspection): connectors,
  credentials and network from day one, against the adoption-friction
  driver.
- **Registry only** (no verification): sees nothing outside itself.
- **Runtime policy decision point** (authorizing tool-calls): a different
  product; out of v1 with no roadmap promise.
- **Flat model** (agent → credential, no tool node): no graph, so the
  public promise to detect escalation paths has nothing to analyze.
- **Re-opening the language decision:** the decisive criterion has not
  changed.

## Consequences

- The registry DSL (`02`) is designed around TypeScript's type system
  exactly as pluvian's is.
- Distribution (`03`) is built around `npx` and `engyos.json`.
- The repo goes public before the first publish, so `--provenance`
  works and the specs are public like pluvian's.
- No npm stub: the `@erkos` scope is owned, which is the squat
  protection. First publish is the first npx-able slice
  (`03` §"The v0 slice").
- Development follows TDD and the same gate; the workflows copy from
  pluvian with `working-directory: packages/cli`.
