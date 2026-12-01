# 03 — Sources and Checks (engine, CLI, distribution)

Status: **Decided.** What the engine reads, what it reports, and how it
ships. It is engyos's reading of pluvian's `06-engine-architecture.md`
and `03-distribution-and-cli.md`; every precept mapped in
`00-architecture-decision-record.md` applies. Read
`02-identity-registry.md` first for the model the engine consumes.

## The pipeline (E1, E4, E5)

```
readEngineConfig ─► enforceVersion ─► loadRegistry ─┐
                                                    ├─► evaluate ─► report
          collectSources ─► normalize ─────────────┘
```

- **readEngineConfig / enforceVersion** read `engyos.json` and refuse on
  a version mismatch. Always first. On the `Result` failure track, never
  `process.exit`.
- **loadRegistry** loads `.engyos/registry.ts` through jiti and folds
  every entity's `validate()` with `combineWithAllErrors`. A fold, not a
  railway: every bad entry at once.
- **collectSources** runs one adapter per `SourceKind`. A source that
  *cannot be read* (an unreadable file, malformed YAML) is operational:
  the failure track. A source that *is not available in this context*
  (the process environment on a CI runner) is data: recorded in the
  source summary, never an error.
- **normalize** turns each adapter's raw output into the `Observed` model.
  Unresolvable shapes are represented explicitly, never guessed.
- **evaluate** is **total**: `(registry, observed, context) =>
  CheckReport`. It has no operational failure mode. It is the pure
  transform at the end of the railway (`.map`, not `.andThen`), and
  internally a fold over checks × observations.
- **report** renders `Ok(CheckReport)` or `Err(EngineError)`.

### Rule 1, unchanged (E2): findings live on the success track

A credential without a vouch is a *successful* check that found a
governance breach. Only "engyos could not do its job" is an `Err`: config
missing, registry invalid, a workflow that does not parse, a path that
does not exist. "engyos crashed" and "engyos worked and your registry is
non-compliant" must stay distinguishable to CI.

### Rule 2, sharpened (E3): three outcomes, and the third carries a reason

```typescript
export interface CheckReport {
  readonly violations:       Violation[]      // checks that fired
  readonly passed:           number           // vouches verified against what exists
  readonly couldNotEvaluate: Unevaluable[]    // seen, and not judged
  readonly inbox:            number           // pending entries awaiting a sponsor
  readonly sources:          SourceSummary[]  // what was read, and what was not
}
```

For a local agent the third category is the main path, not the exception
(`01-product-overview.md` §"Measured"). Every entry says why, with a typed
reason the report layer renders exhaustively:

```typescript
export enum ReasonKind {
  SourceUnavailable = 'source_unavailable',  // the process env on a CI runner
  Unparseable       = 'unparseable',         // a config the adapter does not understand
  DefaultApplies    = 'default_applies',     // no `permissions:` block; repo settings decide
  Indirected        = 'indirected',          // the value arrives via a command or keychain
}

export interface Unevaluable {
  readonly reason: ReasonKind
  readonly detail: string
  readonly location: SourceLocation
}
```

Never a silent pass, and never an `Err` (P7): a `couldNotEvaluate` entry
exits 0 and is always printed.

## Sources (v1: three)

Every adapter has the same contract, the engyos reading of pluvian's
`hcl/` boundary (E8): the engine never sees a parser's raw type.

```typescript
export const collect:   (kind: SourceKind, ctx: SourceContext) => Result<RawObserved[], EngineError>
export const normalize: (raw: RawObserved[]) => Result<Observed[], EngineError>
```

| Source | Reads | Yields | Cannot see |
|---|---|---|---|
| `GithubWorkflow` | `.github/workflows/*.yml` | every `secrets.X` reference (the name), every `id-token: write` (a federated identity claim), every `permissions:` grant that includes a `write` (read-only grants are exempt) | secret values; permissions when the block is absent (repository settings: `DefaultApplies`); what a reusable workflow does |
| `McpConfig` | `.mcp.json`, `opencode.json`, `opencode.jsonc`, `.claude/settings.json`, `.cursor/mcp.json` at the project root | each server, its command, the *names* of the env variables and headers it is given | credentials a server reads from the inherited environment on its own |
| `ProcessEnv`, `EnvFile` | `process.env` (names) and `.env*` / `.envrc` (names). Local runs only | credential-like variable names present in the agent's environment | values (never read); variables a `use` directive adds after the scan |

### The normalized model

```typescript
export interface SourceLocation {
  readonly source: SourceKind
  readonly file: string
  readonly line: number
}

export type Observed =
  | { readonly kind: 'credential'                  // something a holder presents
      readonly credentialKind: CredentialKind
      readonly via: Via
      readonly name: string                         // secret name, env name, provider
      readonly scopes: Scope[]                      // from `permissions:`; else []
      readonly holder: WorkloadHint                 // which workflow or config it sits in
      readonly location: SourceLocation }
  | { readonly kind: 'inheritance'                  // a credential-like env name
      readonly name: string
      readonly location: SourceLocation }

export interface WorkloadHint {
  readonly kind: WorkloadKind
  readonly path: string                             // matched against agent.runsIn
}
```

Matching is file-level in v1: a workflow is one workload, whatever its
jobs.

### Rules the adapters live by (P7, D3)

- **Shape, never content.** An adapter classifies each value as a
  literal, a reference or an indirection, and nothing more: it never
  records, hashes or prints a value. A `ProcessEnv` adapter enumerates
  keys and stops. A `McpConfig` adapter reads the *keys* of an `env` or
  `headers` object and writes `<redacted>` for every value before
  anything else sees it. A literal under a credential-like key is an
  observed credential, `Via.Literal`, vouched like any other; unvouched,
  it blocks. This is pluvian's `denyPlaintextLocalSecret` rule: the name
  and the fact that the value is a literal decide, never what it says.
- **Parse, do not grep.** Adapters parse the file's format (YAML, JSON,
  JSONC) and walk the structure. The inventory showed why: "token" in a
  skill file is an LLM token budget, and a keyword search over text is
  mostly false positives. Markdown is never a source.
- **Empty is a fact about coverage, not a pass.** A present but empty
  config is recorded in `sources` as scanned-and-empty; it never becomes
  "no credentials here."
- **Two namespaces.** `NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}` is one
  credential (`NPM_TOKEN`) exposed under another name; the adapter follows
  the reference, not the env key.
- **Secret-like names, with the config-flag skip.** A variable counts as
  credential-like when its name contains `TOKEN`, `KEY`, `SECRET`,
  `PASSWORD` or `CREDENTIAL` and does not end in a configuration suffix
  (`_enabled`, `_timeout`, `_count`, `_mode`, `_provider`, `_max_length`,
  ...): the rule pluvian applies to Terraform variables in
  `denyInsensitiveVariable`. `MAX_TOKENS` is a budget, not a credential.
- **The automatic token, by its grants.** `GITHUB_TOKEN` exists in every
  workflow, so it is a credential only when `permissions:` grants it a
  `write`; read-only grants are exempt. `id-token: write` is not a token
  grant: it is the federated identity claim. An absent `permissions:`
  block means repository settings decide, which the engine cannot see:
  `couldNotEvaluate(DefaultApplies)`, exit 0. engyos does not lint
  permissions in v1.
- **Paths and line endings.** `path.join` everywhere, separators
  normalized in every reported location, CRLF tolerated, files found with
  a glob library, never a shell glob.

## Checks (built-in, one evaluator per `CheckKind`)

v1 has no user-authored rules (`02` §"What the registry does not have").
The checks are the product's invariants and its drift detection. Adding
one is adding a `CheckKind` member and one evaluator; exhaustive dispatch
makes a missing evaluator a compile error (E9).

| `CheckKind` | Fires when | Effect | Where |
|---|---|---|---|
| `UnvouchedCredential` | an observed credential has no vouch for its holder and name | **Block** | local and CI |
| `ExpiredVouch` | a vouch is past `.until()` and its credential is still observed | **Block** (fail closed) | both |
| `PhantomVouch` | a vouch's credential is observed nowhere among the sources that were available | Warn | both |
| `ScopeExceeded` | an observed credential carries scopes its covering vouch does not list | **Block** | both |
| `UncoveredPath` | an agent uses a tool, the tool holds a credential, and no vouch covers agent → tool → credential | **Block** | both |
| `InheritedWithoutVouch` | a credential-like variable is in the environment and no inherited vouch in the repository names it | **Block** | local only; `couldNotEvaluate(SourceUnavailable)` in CI |

Matching is by reference and enum, never by fuzzy text: `secrets.NPM_TOKEN`
matches a credential declared `via(Via.SecretRef, 'NPM_TOKEN')`; a
`permissions:` grant of `contents: write` matches
`GithubPermission.ContentsWrite` exactly. A vouch lists the scopes it
covers; anything observed outside that list is `ScopeExceeded`. There is
no prefix or wildcard scope in v1.

A vouch whose credential arrives through a source that was not available
in this run (an `Env` reference on a CI runner) is
`couldNotEvaluate(SourceUnavailable)`, never `PhantomVouch`: absence is
only a finding among sources that were actually read.

**Inheritance is judged against the union.** Locally the process
environment is the developer's, not one agent's, so a credential-like
name is covered if any inherited vouch in the repository lists it.
Attributing it to a specific agent, or to the current git user, is v1.x
(`04-phases.md`).

**Expired means expired.** pluvian's exception rule applies verbatim: a
vouch past its date fails closed and the check re-enforces; the report
warns as the date approaches (30 days) while the vouch is still valid.

**Escalation, honestly named.** `UncoveredPath` is the v1 slice of the
public promise to detect privilege-escalation paths: it finds a path to a
credential that no sponsor covers. Detecting that a sponsor vouched for
more than the sponsor holds requires modelling sponsor authority, which is
policy and arrives with the DSL in v1.x (`04-phases.md`).

### `EngineError` (E6)

```typescript
export type EngineError =
  | { kind: 'ConfigNotFound';     path: string }
  | { kind: 'ConfigInvalid';      path: string; detail: string }
  | { kind: 'VersionMismatch';    required: string; running: string }
  | { kind: 'RegistryLoadFailed'; path: string; detail: string }
  | { kind: 'RegistryInvalid';    errors: ValidationError[] }   // accumulated
  | { kind: 'PathNotFound';       path: string }
  | { kind: 'ParseFailed';        file: string; detail: string }
```

Extend by adding a variant; the compiler surfaces every renderer.

## Effects and exit codes (E11)

The pluvian contract, unchanged:

- **Block** → exit **1**. The pipeline stops.
- **Warn** → exit **0**. Printed prominently, never fails the build.
- **couldNotEvaluate** → exit **0**, always printed with its reason, never
  silent. Blocking on an honest gap would turn CI red for every inherited
  vouch, because CI cannot see the environment.
- **Err** (operational) → exit **2**. `renderError` prints the variant
  and, for `VersionMismatch`, the exact fix:
  `npx @erkos/engyos@<required> check`.

A `--strict` flag that turns `couldNotEvaluate` into a failure is a v1.x
option for teams that want fail-closed, not a v1 default.

## Module boundaries (E9)

```
packages/cli/
├── bin/engyos.js
└── src/
    ├── vocabulary/   ← enums. LEAF: depends on nothing; imported by the registry surface and the engine
    ├── registry/     ← builders, validate(), loadRegistry(), importRegistryModule (jiti)
    ├── sources/      ← one adapter per SourceKind (workflows/, mcp/, env/) + normalize → Observed
    ├── engine/       ← evaluate(registry, observed, ctx) → CheckReport; one evaluator per CheckKind
    ├── report/       ← CheckReport / EngineError → terminal | JSON
    ├── version/      ← engyos.json read + enforcement
    └── result/       ← Result<T,E> + EngineError (hand-rolled, copied from pluvian)
```

Dependency direction: `vocabulary/` is the leaf; `registry/`, `sources/`
and `engine/` depend on it; `engine/` depends on the `Observed` type but
never on a parser; `report/` depends on `engine/`'s output types; nothing
depends on `report/`.

## The v0 slice

The first npx-able build, and the first publish, is deliberately narrow.
Same criterion as pluvian's slice: prove the bet on real data before more
design.

- Registry: `agent`, `credential`, `vouch` (Declared mode only).
- Source: `GithubWorkflow` only.
- Checks: `UnvouchedCredential`, `ExpiredVouch`, `PhantomVouch`,
  `ScopeExceeded`.
- `init` adopts workflows into the inbox; `check --format text|json`.

Proven against real repositories (this machine's `laya` and `pluvian`
workflows carry eight distinct secret names and four `id-token: write`
claims between them). Next, in order: the process-environment source and the
inherited vouch, then MCP configs and `UncoveredPath`.

## Distribution (D1, D2)

```bash
npx @erkos/engyos@0 check
```

### `engyos.json`

```json
{
  "version": "0.1.0",
  "registry": ".engyos/registry.ts",
  "sources": {
    "workflows": ".github/workflows",
    "mcpConfigs": [".mcp.json", "opencode.jsonc", ".claude/settings.json"],
    "env": true
  }
}
```

Committed to the repository, read on every invocation, enforced first.
`env: false` opts a repository out of reading the process environment;
the check then reports `couldNotEvaluate(SourceUnavailable)` locally too,
by choice. Never `@latest` in any script, CI template or example.

## CLI

### `engyos init` (D5): adopt what exists

`init [dir]` scans the sources and writes `engyos.json` and
`.engyos/registry.ts`, refusing to overwrite either. The scaffold is not
empty: every observed credential becomes a `pending(...)` entry in the
inbox with its location, and every workflow that carries a credential
becomes a skeleton `agent(...).runsIn(...)`. Nothing is vouched; a vouch
without a sponsor is invalid by construction. The developer's first MR
promotes each pending entry to a vouch with a named sponsor and a date,
or deletes it. **The scaffold is a best-effort guess, to be reviewed**,
exactly as pluvian's `init` maps environment folders.

`init` then prints, and does not write, the self-check snippet:

```markdown
<!-- engyos: identity registry. Read .engyos/registry.ts before giving an agent a credential. -->
Before adding a secret, token, or MCP server to this repository, or using
one that is not in `.engyos/registry.ts`, stop and ask who vouches for it.
Never write a vouch without a named sponsor and an expiry. Run
`npx @erkos/engyos check` after changing workflows, MCP configs, or the registry.
```

The developer pastes it into `AGENTS.md` or `CLAUDE.md`. engyos does not
edit those files on its own: a repository's instructions to its agents are
the owner's to write. The snippet is the bottom-up wedge, the transplant
of pluvian's agent-loop adoption: the agent consults the registry before
using a credential it has not seen.

### `engyos check`

`check [dir] [--format text|json]`. The project root is where
`engyos.json` lives; there is no per-source positional.

## Output formats (D4)

- **Terminal** (default): color only on a real TTY, `NO_COLOR` honored,
  every finding pointing at `file:line`, the three outcome groups kept
  visually distinct, the inbox count and the source summary always shown.
- **JSON** (`--format json`): frozen `schemaVersion: 1`, the
  `CheckReport` shape above, for CI artifacts and the phase-2 aggregation.
- **SARIF**: v1.x, when an editor or GitHub Code Scanning integration
  needs it.

## CI and pre-commit

```yaml
# GitHub Actions
- name: Identity registry check
  run: npx @erkos/engyos@0 check --format json > engyos-report.json
```

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: engyos-check
        name: engyos Identity Registry Check
        language: node
        entry: npx
        args: ['@erkos/engyos', 'check']
        files: (\.github/workflows/.*\.ya?ml|\.mcp\.json|opencode\.jsonc?|\.claude/settings\.json|\.engyos/.*|engyos\.json)$
        pass_filenames: false
```

The pre-commit hook is the only automated layer that sees the developer's
environment; CI sees the repository and says so in `sources`.

## Not in v1

Home-directory harness configs (`~/.zcode`, `~/.claude`, `~/.npmrc`),
GitLab and other CI systems, SARIF, `--strict`, reusable-workflow
following, per-org rules. Each is listed with its trigger in
`04-phases.md`.
