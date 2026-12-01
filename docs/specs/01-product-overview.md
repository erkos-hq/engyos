# 01 — Product Overview

## The problem

AI agents hold credentials: service accounts, API keys, OAuth tokens,
federated workload identities. They get them the way software always got
them, through environment variables, secret references in CI, config
files and keychain-backed logins. What is new is the population and the
vouching. A team that had a handful of service accounts now spawns agents
per repository, per workflow, per developer laptop, and each one inherits
or is handed credentials by someone who rarely writes down that they did.

The question stops being "who has access" and becomes **"who vouches for
each identity that has access."** Today the honest answer is usually:
nobody in particular. The credential exists, the agent uses it, and no
record ties the two to an accountable human, a scope and an expiry.

The worst case is the most common one. A local coding agent runs under the
developer's own session and inherits everything that session can reach:
the shell environment, the keychain, `~/.npmrc`. That is inheritance by
default, the least governed grant in the estate, and nothing today makes
it visible.

## The insight that makes agent credentials governable, and a measurement

pluvian's bet was that AI-generated infrastructure is explicit and
literal, so static analysis of the text catches most real violations
without credentials or state. The analogous bet for engyos: **agents are
configured by text**, so what they hold should be legible where they are
configured: `secrets.X` and `permissions:` blocks in workflows, MCP
server declarations, `.env` files.

> **This is a bet, and it was measured on the first day (2026-12-01).**
> A read-only inventory of one developer machine (four harnesses:
> Claude Code, opencode, ZCode, Gemini/Antigravity; structure only,
> values redacted) found:
>
> - **CI is fully legible.** `secrets.X` references, `id-token: write`
>   (a federated identity claim, no stored secret at all) and
>   `permissions:` blocks are all plain text. On this machine alone:
>   `HF_TOKEN` referenced eight times, signing keys, Maven Central and
>   npm tokens, two Marketplace PATs, four workflows minting OIDC tokens.
> - **The local agent is not legible.** The primary harness stores zero
>   provider credentials in text (the login lives in the keychain); two
>   harnesses store no credentials at all; MCP servers are local commands
>   that inherit the shell environment. Credentials reach local agents
>   through the **process environment**, not through config files.
> - **Literal secrets in text are rare and accidental** (`~/.npmrc`,
>   per-session IDE lock files, one harness's provider config).
> - **Keyword search lies.** "token" in a skill file is an LLM token
>   budget. Empty-but-present config files exist. An env name and the
>   secret it wraps are two namespaces (`NODE_AUTH_TOKEN: ${{
>   secrets.NPM_TOKEN }}`).
>
> One machine is evidence, not proof, and this one is unusually clean (no
> cloud SDK credentials on disk). But the shape is clear enough to design
> against: **the bet holds where agents are configured for CI and fails
> where they are configured for a laptop.** Hence the three v1 sources
> (`03-sources-and-checks.md`): workflows first, because they are the
> legible case; environment variable *names* second, because names are
> the only handle a static engine gets on inheritance; and honest
> degradation everywhere else.

## Product philosophy: Prose as Code, applied to a registry

pluvian's thesis is that governance rules must be legible to the person
accountable for them. engyos applies the same thesis to a record instead
of a rule. The registry is TypeScript with typed builders, deliberately
disciplined to read like a sentence (`02-identity-registry.md`):

```typescript
vouch('release-bot', 'npm-publish')
  .by(SponsorKind.Github, 'ealmachado')
  .scope(NpmScope.Publish)
  .until('2027-03-01'),
```

Read aloud: "ealmachado vouches that release-bot may hold npm-publish for
publish, until 2027-03-01." A security architect who has never written
TypeScript can read that in an MR diff and approve or reject it on
comprehension, not trust.

Every DSL precept pluvian established applies here unchanged: no bare
strings for domain values (regular `enum`s), load-time validation in
Railway Oriented Programming form, never a silent pass, no `.build()`
ceremony. `00-architecture-decision-record.md` maps them precept by
precept.

## The registry is the product; the engine proves it; the builder comes last

1. **v1: registry plus static engine.** A committed, reviewable record of
   which agents and tools hold which credentials, who vouched, with what
   scope and expiry, verified against what exists as text. No network,
   no credential values, no IdP.
2. **Phase 2: live read-only introspection.** Connectors that read an
   IdP, a cloud IAM or a secret manager to turn `couldNotEvaluate` entries
   into verdicts; aggregation across repositories; the per-org policy
   DSL.
3. **Phase 3: the builder.** Issuing or brokering short-lived credentials
   *as the registry says they should be*. Issuing only makes sense once
   the registry is the source of truth; then "issue" is "give what the
   registry vouches for."

The order is the point. An issuing authority needs to be in the request
path and needs trust; a registry earns that trust by being the honest
observer first.

## Positioning against existing categories

| | Secrets scanners | Secret managers | Identity governance (IGA) | Workload identity | Policy engines | **engyos** |
|---|---|---|---|---|---|---|
| Question answered | "Is a secret leaked in text?" | "Where is the secret stored, who can inject it?" | "Who is this person, what access do they have?" | "What is this workload?" | "Is this action allowed right now?" | "Which agent holds this credential, and who vouches for it?" |
| Unit of record | a literal value | a secret | a human identity and its entitlements | a workload's identity | a request | the vouch: agent, credential, sponsor, scope, expiry |
| Reads secret values | yes, to detect | yes, to store | no | no | no | **never** |
| In the request path | no | at injection | no | at authentication | yes | no |
| Agent-first | no | no | no (human-first) | workload-first | no | yes |

engyos does not compete with any column. It sits next to them: the
scanner finds leaked literals, the manager stores them, the IdP
authenticates, the policy engine decides at runtime. engyos is the record
that says which agent may hold what, and who stands behind it. Phase 2
will read from the managers and the IdP instead of inferring.

## Target users: two entry ramps, v1 serves the bottom

As in pluvian, the user and the buyer are different people and there is
no single ladder.

### Bottom-up: the developer with local agents (the v1 user)

A developer running coding agents on a laptop and in CI. They will not
adopt an identity registry for its own sake; they adopt it when it costs
nothing (`npx`, no credentials) and when the agent itself carries the
check in its loop. `engyos init` adopts what already exists into a draft
the developer reviews in one MR, and prints a snippet for `AGENTS.md`
that tells the agent to consult the registry before using a credential it
has not seen. The developer's win is a one-glance answer to "what do my
agents hold, and did I say they could."

### Top-down: the security architect and the platform team (the buyer)

The conversation that seeded engyos was a consulting company asking
exactly this question at organizational scale. That buyer needs
aggregation across repositories, live IdP data and per-org policy: phase
2. v1 serves them in one way only. The registry format is designed to be
aggregatable (one registry per repository, legible ids, a namespace that
becomes `owner/repo` when rolled up), so the top-down ramp does not
require a migration later.

### Trailing beneficiary: compliance and audit

An auditor's question ("show me every agent that can publish to npm, and
who approved it") becomes a search over committed registries plus the CI
history of `engyos check --format json`.

## The three-layer defense, adapted

1. **Review time:** the registry lives in the repository; every vouch is
   an MR diff a named human approved.
2. **Local:** `npx @erkos/engyos check` before a commit. This is the only
   layer that sees the process environment, so it is the only layer that
   can judge inheritance.
3. **CI:** the same engine, the same `engyos.json` pin, on every push. It
   cannot see a developer's environment and says so.

## What engyos explicitly is not (v1)

- Not a runtime policy decision point. It does not authorize tool-calls.
- Not a secret store, and not a secrets scanner: it never reads a
  credential value, not even to hash it.
- Not an IdP and not an issuer.
- Not the governor of the credential that *powers* the agent (the
  harness's own provider key or OAuth login). engyos governs what the
  agent uses to act on resources. Provider credentials are representable
  (`Purpose.ProviderAuth`) and never flagged.
- Not a multi-repo dashboard, not a cloud service, not a GitLab
  integration: all phase 2.
