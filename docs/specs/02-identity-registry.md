# 02 — Identity Registry (the DSL)

Status: **Decided.** This document defines `.engyos/registry.ts`: the
file a developer or platform team writes and an accountable human reads
in an MR. It is engyos's most important artifact, and it follows every
DSL precept pluvian established (`00-architecture-decision-record.md`,
§"What engyos inherits"). Where a precept needs an engyos-specific
reading, this document says so explicitly.

## Design rule: no bare strings for domain values (inherited, P1)

Every domain concept is a TypeScript `enum`. Regular `enum`, not
`const enum`, for the same reason pluvian documents: `const enum` cannot
be inlined across files under `isolatedModules`, and the typo-safety is
identical.

```typescript
// WRONG — compiles, and silently never matches anything
vouch('review-bot', 'npm-publish').by('github', 'ealmachado')  // bare string
credential('npm-publish').kind('key')                          // undefined at runtime
vouch('review-bot', 'npm-publish').scope('pubish')             // typo, nothing matches

// RIGHT — a compile error in the author's editor, a load-time error otherwise
vouch('review-bot', 'npm-publish').by(SponsorKind.Github, 'ealmachado')
credential('npm-publish').kind(CredentialKind.Key)
vouch('review-bot', 'npm-publish').scope(NpmScope.Publish)
```

**The line between vocabulary and identifier.** pluvian already draws
it: resource types, ports and effects are enums; the resource *name* in
an exception (`resource: 'aws_security_group.legacy_migration'`) and the
provider names in `denyFloatingProviderVersion` are strings, because they
are open-world instance identifiers, not closed concepts. engyos uses the
same line:

| Vocabulary (enum, in `vocabulary/`) | Identifier (string, an instance name) |
|---|---|
| `CredentialKind`, `VouchMode`, `Via`, `Purpose` | agent and tool ids (slugs) |
| `WorkloadKind`, `ToolKind`, `SourceKind` | secret names (`NPM_TOKEN`), env names, file paths |
| `SponsorKind`, `FederatedProvider`, `GrantType` | sponsor handles (`ealmachado`), audiences |
| per-target scopes (`GithubPermission`, `NpmScope`) | expiry dates (`YYYY-MM-DD`) |

A typo in an identifier cannot become a silent gap either: the observed
side is then reported as unvouched (`03-sources-and-checks.md`), so the
mistake surfaces as a finding, never as a pass.

**Targets the package does not know.** A private API, an internal tool:
the org defines its own vocabulary in its registry with the `scopes()`
factory and uses it like an enum. A bare string does not type-check
where a `Scope` is expected, so a typo is a compile error, and a string
lives only in a vocabulary definition, exactly as in an `enum`. P1 holds
without exception.

## The model

Four entities and one holding area:

```
              vouch(agent | tool, credential).by(sponsor).scope(...).until(...)
                              │
   agent ──uses──► tool ──holds──► credential
     │                                   │
     └── runsIn(workload)                └── kind: Key | OidcClient | WorkloadIdentity

   inbox: what `init` found and nobody has vouched for yet
```

- An **agent** is a named non-human principal. It binds to a *sponsor*
  (through vouches) and to a *workload* (where it runs). It never binds
  to a key: keys rotate, the agent does not.
- A **tool** is what the agent invokes to act: an MCP server, a command,
  a skill. Tools are nodes because they are the actual credential holders
  in practice (an MCP server is a local command that inherits the
  environment).
- A **credential** is what a holder presents to a resource: a key, an
  OIDC client, a federated workload identity. It is attached to a holder
  by a vouch, never owned outright.
- A **vouch** is the record: *sponsor vouches that holder may hold
  credential, for scope, until date.* It is the first-class entity; the
  product is named after it.
- The **inbox** holds what exists in the sources but has no sponsor yet.
  It is not a vouch (a vouch without `.by()` is invalid by construction).
  Promoting an entry is an MR that moves it from `inbox` to `vouches`.

A **sponsor** is the accountable human (or team). A **workload** is where
the principal runs. **Inheritance** is a vouch mode: the holder inherits
the sponsor's own session, limited to the named environment variables, and
only the session's owner can vouch for it.

## Canonical vocabulary (v1 starter set)

One leaf module per domain; `core.ts` is imported by both the registry
surface and the engine (P4). Extend by adding a member, never a bare
string, and only in the module that owns the concept.

```typescript
// vocabulary/core.ts
export enum CredentialKind {
  Key              = 'key',
  OidcClient       = 'oidc_client',
  WorkloadIdentity = 'workload_identity',
}

export enum VouchMode {
  Declared  = 'declared',   // the holder is given the credential
  Inherited = 'inherited',  // the holder inherits the sponsor's session
}

// How a credential reaches its holder.
export enum Via {
  SecretRef = 'secret_ref',  // secrets.X in a workflow
  Env       = 'env',         // an environment variable, by name
  File      = 'file',        // a config or dotfile
  Federated = 'federated',   // exchanged at runtime, no stored secret
  Literal   = 'literal',     // a literal in text (rare; always worth a look)
}

export enum Purpose {
  ResourceAccess = 'resource_access',  // what the agent uses to act
  ProviderAuth   = 'provider_auth',    // what powers the agent; never flagged
}

export enum WorkloadKind {
  GithubWorkflow = 'github_workflow',
  McpServer      = 'mcp_server',
  Cli            = 'cli',
  Host           = 'host',
}

export enum ToolKind { Mcp = 'mcp', Command = 'command', Skill = 'skill' }

export enum SourceKind {
  GithubWorkflow = 'github_workflow',
  McpConfig      = 'mcp_config',
  ProcessEnv     = 'process_env',
  EnvFile        = 'env_file',
}

export enum SponsorKind {
  Github  = 'github',
  Email   = 'email',
  OidcSub = 'oidc_sub',   // an IdP subject; resolves in phase 2
}
// A sponsor is always a person in v1. Teams arrive with the policy DSL.

export enum FederatedProvider {
  GithubActionsOidc = 'github_actions_oidc',
  AwsIamFederation  = 'aws_iam_federation',
  GcpWif            = 'gcp_wif',
  AzureWif          = 'azure_wif',
  KubernetesSa      = 'kubernetes_sa',
  Spiffe            = 'spiffe',
}

export enum GrantType {
  ClientCredentials = 'client_credentials',
  AuthorizationCode = 'authorization_code',
  RefreshToken      = 'refresh_token',
  DeviceCode        = 'device_code',
}

export enum Effect { Block = 'block', Warn = 'warn' }
// RequireApproval is added with the policy DSL (v1.x), not before.
```

```typescript
// vocabulary/github.ts — closed sets, verified against GitHub's docs
// the way pluvian verifies its AWS resource enum.
export enum GithubPermission {      // a `permissions:` grant
  ActionsRead     = 'actions:read',
  ContentsRead    = 'contents:read',
  ContentsWrite   = 'contents:write',
  IdTokenWrite    = 'id-token:write',
  IssuesWrite     = 'issues:write',
  PackagesWrite   = 'packages:write',
  PullRequestsWrite = 'pull-requests:write',
}

export enum GithubTokenScope {      // classic token and OAuth scopes
  Repo           = 'repo',
  Workflow       = 'workflow',
  ReadOrg        = 'read:org',
  AdminOrgHook   = 'admin:org_hook',
}
```

```typescript
// vocabulary/npm.ts
export enum NpmScope { Read = 'read', Publish = 'publish' }
```

```typescript
// vocabulary/scope.ts — the union the engine and the builders use
export type Scope = GithubPermission | GithubTokenScope | NpmScope | OrgScope
// OrgScope is a branded string; only the factory can make one, so a
// bare string never type-checks where a Scope is expected.
export const scopes: <T extends Record<string, string>>(
  members: T,
) => { readonly [K in keyof T]: OrgScope }
```

## The type-safety layers, as applied here (P2)

| Layer | v1? | Why |
|---|---|---|
| 1. Enums for every domain value | **Yes** | the table above |
| 3. Discriminated unions | **Yes, for credentials and vouches** | a key, an OIDC client and a federated identity carry different fields; the union narrows per kind in every evaluator |
| 4. `ts-pattern` `.exhaustive()` | **In the engine**, once `CheckKind` grows past the v1 set | one evaluator per `CheckKind`, exhaustive dispatch |
| 6. Load-time validation in ROP form | **Yes** | `validate()` on every entity; the runtime backstop for a loader that strips types |
| 2. Branded types, 5. Zod | No | no concrete trigger; the registry is authored locally in TypeScript |

## Builders

Fluent, no `.build()`, validated once at load (P3). Signatures only.

```typescript
export interface AgentBuilder {
  runsIn(kind: WorkloadKind, path: string): this
  uses(...toolIds: string[]): this
  validate(index: number): Result<Agent, ValidationError[]>
}

export interface ToolBuilder {
  kind(kind: ToolKind): this
  runs(command: string): this                 // the server name or command, as declared
  declaredIn(kind: SourceKind, path: string): this
  validate(index: number): Result<Tool, ValidationError[]>
}

export interface CredentialBuilder {
  kind(kind: CredentialKind): this
  via(via: Via, name: string): this           // SecretRef: 'NPM_TOKEN'; Env: 'GITHUB_TOKEN'
  federated(provider: FederatedProvider): this // WorkloadIdentity only
  grantTypes(...types: GrantType[]): this      // OidcClient only
  purpose(purpose: Purpose): this              // default ResourceAccess
  validate(index: number): Result<Credential, ValidationError[]>
}

export interface VouchBuilder {
  by(kind: SponsorKind, handle: string): this
  scope(...scopes: Scope[]): this              // Declared mode
  inheritsSession(): this                      // switches to Inherited mode
  env(...names: string[]): this                // Inherited mode: what may be inherited
  until(date: string): this                    // ISO date; required
  validate(index: number): Result<Vouch, ValidationError[]>
}

export const agent:      (id: string) => AgentBuilder
export const tool:       (id: string) => ToolBuilder
export const credential: (id: string) => CredentialBuilder
export const vouch:      (holderId: string, credentialId?: string) => VouchBuilder
export const pending:    (location: string, ref: string) => InboxEntry
```

## Validation (Layer 6, ROP form, P5)

Each builder's `validate(index)` returns
`Result<Entity, ValidationError[]>` and **accumulates** every problem.
`loadRegistry` folds them with `combineWithAllErrors`, so one invalid
registry reports every bad entry at once, as
`Err({ kind: 'RegistryInvalid', errors })`.

What is invalid, per entity:

- **agent:** no `runsIn`; duplicate id; a `uses` id that is not declared.
- **tool:** no `kind`; duplicate id.
- **credential:** no `kind`; `via` missing for `Key`; `federated` on a
  non-`WorkloadIdentity` kind; `grantTypes` on a non-`OidcClient`; an
  `OidcClient` without `grantTypes`; duplicate id.
- **vouch:** no `.by()` (a vouch without a sponsor is the thing the
  product exists to prevent); no `.until()`; a `Declared` vouch without
  `.scope()`, or whose holder or credential id is undeclared; an
  `Inherited` vouch with a credential argument, or with `.scope()`
  instead of `.env()`, or naming no variables, or whose holder is a tool
  (tools do not inherit). A `.until()` already in the past is **valid**:
  failing closed on it is the engine's job (`03`).
- **registry:** an inbox entry that duplicates a vouch.

## Credential shapes (discriminated union)

```typescript
export type Credential =
  | { readonly id: string; readonly kind: CredentialKind.Key
      readonly via: ViaReference; readonly purpose: Purpose }
  | { readonly id: string; readonly kind: CredentialKind.OidcClient
      readonly grantTypes: GrantType[]; readonly purpose: Purpose }
  | { readonly id: string; readonly kind: CredentialKind.WorkloadIdentity
      readonly federated: FederatedProvider; readonly purpose: Purpose }

export interface ViaReference { readonly via: Via; readonly name: string }
```

Adding a `CredentialKind` is a compile error in every evaluator until each
one handles it: the exhaustiveness pluvian gets from `Condition`.

## Vouch shapes

```typescript
export type Vouch =
  | { readonly mode: VouchMode.Declared
      readonly holder: string              // an agent or a tool id
      readonly credential: string
      readonly sponsor: Sponsor
      readonly scopes: Scope[]
      readonly until: string }
  | { readonly mode: VouchMode.Inherited
      readonly holder: string              // always an agent
      readonly sponsor: Sponsor            // the session's owner
      readonly env: string[]               // variable names the holder may inherit
      readonly until: string }

export interface Sponsor { readonly kind: SponsorKind; readonly handle: string }
export interface InboxEntry { readonly location: string; readonly ref: string }
```

## Loading (E10)

`.engyos/registry.ts` is TypeScript the user authored, so the engine
loads it with jiti (pure JavaScript, no native dependency, no build step
for the author), isolated behind `importRegistryModule(path)`, the same
way pluvian isolates `importSpecModule`. The loader strips types and does
not type-check: the typo-safety comes from the author's editor and an
optional `tsc --noEmit` on the registry in CI. `validate()` is the runtime
backstop and is not optional.

Executing the registry is running the org's own code in the org's own
repository, the same trust model as pluvian's spec. No sandbox in v1.

## Worked example: a realistic starter registry (P6)

```typescript
// .engyos/registry.ts
import { agent, tool, credential, vouch, pending, scopes } from '@erkos/engyos'
import {
  CredentialKind, Via, Purpose, WorkloadKind, ToolKind, SourceKind,
  SponsorKind, FederatedProvider,
} from '@erkos/engyos/vocabulary'
import { NpmScope } from '@erkos/engyos/vocabulary/npm'

// This repository's own vocabulary: a target the package does not know.
const Sigstore = scopes({ Attestation: 'sigstore-attestation' })

export const agents = [
  agent('release-bot')
    .runsIn(WorkloadKind.GithubWorkflow, '.github/workflows/release-ts.yml'),

  agent('code-review')                  // a local coding agent
    .runsIn(WorkloadKind.Cli, 'opencode')
    .uses('codegraph-mcp'),
]

export const tools = [
  tool('codegraph-mcp')
    .kind(ToolKind.Mcp)
    .runs('codegraph')
    .declaredIn(SourceKind.McpConfig, 'opencode.jsonc'),
]

export const credentials = [
  credential('npm-publish')
    .kind(CredentialKind.Key)
    .via(Via.SecretRef, 'NPM_TOKEN'),

  credential('release-oidc')            // minted by the release job; no stored secret
    .kind(CredentialKind.WorkloadIdentity)
    .federated(FederatedProvider.GithubActionsOidc),

  credential('antigravity-key')         // powers a harness; representable, never flagged
    .kind(CredentialKind.Key)
    .via(Via.Env, 'ANTIGRAVITY_API_KEY')
    .purpose(Purpose.ProviderAuth),
]

export const vouches = [
  vouch('release-bot', 'npm-publish')
    .by(SponsorKind.Github, 'ealmachado')
    .scope(NpmScope.Publish)
    .until('2027-03-01'),

  vouch('release-bot', 'release-oidc')
    .by(SponsorKind.Github, 'ealmachado')
    .scope(Sigstore.Attestation)
    .until('2027-03-01'),

  vouch('code-review')                  // inheritance, made explicit
    .inheritsSession()
    .by(SponsorKind.Github, 'ealmachado')
    .env('GITHUB_TOKEN', 'NPM_TOKEN')
    .until('2026-12-31'),
]

export const inbox = [
  pending('.github/workflows/review.yml:41', 'secrets.GITHUB_TOKEN'),
]
```

Read aloud, each one a sentence:

- "ealmachado vouches that release-bot may hold npm-publish for publish,
  until 2027-03-01." passes.
- "ealmachado vouches that code-review may inherit ealmachado's session
  for GITHUB_TOKEN and NPM_TOKEN, until 2026-12-31." passes.
- `pending('.github/workflows/review.yml:41', 'secrets.GITHUB_TOKEN')`
  reads as "found here, nobody has vouched yet." passes.

Before merging any change to a shared registry, apply the same test: if a
line does not read as a sentence a non-programmer understands, change the
line, not the reader.

## What the registry deliberately does not have in v1

- **No rules.** Per-org policy (allowed kinds per environment, maximum
  lifetimes, forbidden scopes, sponsor authority for real escalation)
  arrives in v1.x as pluvian's `rule()` builder, in a separate
  `.engyos/spec.ts`. Nothing here precludes it: rules will evaluate the
  same `Agent`, `Credential` and `Vouch` records the engine already
  consumes.
- **No nesting, no chains.** One level of delegation (agent → tool). A
  tool cannot use another tool in v1; `uses` accepts only tool ids.
- **No approval workflows.** A vouch is approved by the MR that adds it.
