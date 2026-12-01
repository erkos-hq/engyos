# 04 — Phases

Status: **Decided as direction; each item starts on its trigger, not on a
date.** This document records what comes after v1, and what never does, so
neither is re-argued from scratch. The trigger discipline is pluvian's:
add a capability when the specific failure it prevents has happened, not
because it is easy to imagine.

## Phase 1 (v1): registry plus static engine

Shipped scope is `02-identity-registry.md` and
`03-sources-and-checks.md`. The v0 slice, the first npx-able build and
the first publish, is narrower: the registry, the GitHub Actions source,
and the checks that need nothing else (`03` §"The v0 slice").

## Phase 2: see more, and rule

| Item | What | Trigger |
|---|---|---|
| Live read-only introspection | Connectors that *read* an OIDC client list, a cloud IAM, a secret manager; turn `couldNotEvaluate` into verdicts. Never write. | A measured pile of `couldNotEvaluate` that text can never resolve (the `Indirected` and `DefaultApplies` reasons) |
| Home-directory configs | `~/.zcode`, `~/.claude`, `~/.npmrc`: existence of literals, machine by machine | The first user who asks why a literal on their laptop is invisible |
| Policy DSL | `.engyos/spec.ts` with pluvian's `rule()` builder: allowed kinds per environment, maximum lifetimes, forbidden scopes, required sponsors. `Effect.RequireApproval` arrives with it. | The first organization that needs the same rule in more than one repository |
| Real escalation | Modelling what each sponsor may vouch for, so a vouch broader than the sponsor's own authority is a violation. Completes the public promise. | With the policy DSL; it is a rule over sponsor authority |
| Org aggregation | Roll registries up across repositories; the legible id plus `owner/repo` is the namespace. A read-only report, not a service. | The first buyer with more repositories than one MR can hold |
| More sources | GitLab CI, reusable workflows, Kubernetes manifests, Terraform IAM (pluvian's parser already reads it) | The first user on that platform |
| Inheritance attribution | Cover an inherited variable only by a vouch whose sponsor is the current git user (`user.email`), or attribute it to one agent | The first repository where the union is too coarse to mean anything |
| Permissions lint | A `Warn` rule for workflows that do not pin `permissions:` | With the policy DSL |
| Job-level workloads | Match an agent to one job of a workflow, not the whole file | The first workflow where file-level is too coarse |
| SARIF, `--strict` | Output and strictness options | The first integration that asks |

Every phase-2 source and connector is read-only and additive to the
`Observed` model: a new `SourceKind`, one adapter, no engine change.

## Phase 3: the builder

Issuing or brokering short-lived credentials *as the registry says*. The
builder is the reason the registry comes first: once the record is the
source of truth, issuing is "give exactly what is vouched for, for the
vouched scope, until the vouched date." Until then there is nothing
trustworthy to issue from.

Phase 3 decides two things v1 deliberately leaves open:

- Whether engyos sits in the request path as a broker, or only mints on
  demand out of band.
- Whether a **runtime policy decision point** exists. Authorizing each
  tool-call is a different product from a registry; v1 keeps it out with
  no roadmap promise. If the builder needs one, the builder defines it.

Trust is the precondition: an issuing authority is trusted because it was
the honest observer first.

## Explicitly never

- **Reading credential values.** Not to scan, not to hash, not to
  measure. Names and references are the whole diet.
- **Being a secret store.**
- **Being the IdP.**
- **`@latest`** in any script, template or example.
- **A native binary in the shipped package.** The pure-JS boundary is
  what makes `npx` zero-install on every platform (E12).
- **fp-ts.** If the hand-rolled `Result` outgrows itself, neverthrow is
  the alternative.

## Out of scope, not never

Governing the credential that powers the agent (the harness's provider
key or OAuth login). Representable today (`Purpose.ProviderAuth`), never
flagged. Revisit if a buyer asks for provider-spend governance.

## Trust model (inherited)

Executing the registry is running the org's own code in the org's own
repository. No sandbox in v1, for the same reason pluvian defers one: a
sandboxed registry becomes a question only when registries are *fetched*
from somewhere other than the repository that runs them.
