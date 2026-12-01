# /engyos — seed

Working notes for tool #2. Everything here is pre-design — the doc's job
is to not lose context between sessions, not to be right. Expand into a
real spec (pluvian-style `docs/specs/`) when design starts.

## Identity

- **Name:** engyos (ἔγγυος, Greek: "guarantor, surety" — the one who
  stands behind another's identity). Pronounced **EN-yos**. Full naming
  story incl. rejected candidates: pluvian `docs/DECISIONS.md` 2026-11-25.
- **Brand:** slash product, blue `#64B5F6`. Wordmark: one command
  (`node brand/wordmark.mjs '/engyos' '#64B5F6' <out>`).
- **Site:** placeholder page live at erkos.dev/engyos.
- **One-liner (site):** identity governance for AI agents — *"When your
  agents ask for credentials, who vouches for them?"* Verifies and
  manages credentials your agents hold.

## Design direction (as of 2026-12, carried from the founding conversation)

- **IR first, builder second.** The Identity Registry is the core: a
  governed record of which agents hold which credentials, who vouched,
  with what scope/expiry. The credential-builder side (issuing/
  brokering) comes after the registry exists. Seeded by a real
  consulting-company conversation about identity governance for agents.
- **Same thesis as pluvian:** prose-as-code. Rules/registry readable by
  the accountable human, enforced by the engine. Reuse the DSL stance
  where it transfers.
- Pluvian's brand lesson applies: the product name must survive PT/EN
  phonetic screening (the "malurus/mal" story).

## Design started (2026-12-01)

`docs/specs/00-05` are now the source of truth; this seed is history.
`DECISIONS.md` holds the 25 one-liners behind them.

## Open questions (day-one agenda)

All four resolved in Session 1 (2026-12-01); one-liners in `DECISIONS.md`.
Kept struck-through, never deleted.

1. ~~What does an "agent identity" actually bind? (key? OIDC client?
   workload identity? all three?) — defines the IR schema.~~
   Resolved: fiador + workload, never the key; credentials attach via
   grant as a discriminated union.
2. ~~Where does engyos run — a policy engine over existing IdPs (the
   pluvian pattern: static analysis of what EXISTS) vs. an issuing
   authority (it MINTS credentials)? The founding lean was engine-first.~~
   Resolved: registry + static engine; live introspection is phase 2,
   issuing is phase 3.
3. ~~Repo: `erkos-hq/engyos` mono-repo with packages/ like pluvian?~~
   Resolved: `packages/cli`, one package, no root package.json.
4. ~~npm: **@erkos/engyos not reserved yet** (verified 404, 2026-12-01) —
   squat protection, one `npm publish` of a stub away.~~
   Resolved: no stub. The premise was wrong: the `@erkos` scope is owned
   (`@erkos/pluvian`), so squat protection already exists. First publish
   = first npx-able slice, through the release pipeline.

## Predecessors

- pluvian repo: engine + CI + release pipeline to copy conventions from
  (release.yml, staged VSIX lessons, ROP, LESSONS culture).
- erkos.dev: product-page template (ProductHero + sections), site.ts
  entry pattern — the page grows when the product does.
