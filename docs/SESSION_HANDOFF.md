# engyos — Session Handoff

Rolling log. Append per session; never delete prior sections.

## Session 0 — 2026-12-01 — repo founded

**Goal:** a home for /engyos before design starts.

**Shipped:**
- Repo scaffold: AGENTS.md (conventions inherited from pluvian),
  README with the brand wordmark, docs/ memory culture
  (ENGYOS.md seed copied from erkos-dev — this copy is now canonical).
- Identity governance for AI agents; IR-first direction; day-one open
  questions listed in docs/ENGYOS.md.

**Deferred / blocked:**
- @erkos/engyos npm reservation (still unclaimed as of 2026-12-01).
- Everything else — design starts in Session 1.

**Next resume step:**
- Read docs/ENGYOS.md; answer (or sharpen) the four open questions;
  first real deliverable is the design spec (docs/specs/0001-*).

## Session 1 — 2026-12-01 — design session (grilling)

**Goal:** answer the four day-one questions and produce the design spec.

**Shipped:**
- 38 decisions and three evidence entries appended to `docs/DECISIONS.md`
  as they were made (five grilling rounds, the DSL vocabulary, the
  standing rules that every pluvian DSL/engine precept and the whole
  TDD/quality/security gate apply here, and the enum/identifier line).
- Evidence entries in `DECISIONS.md`: (1) local inventory (structure
  only, values redacted). Agent credentials are legible in CI and not in
  laptop-agent config text; process-environment *names* are the only
  static handle on inheritance. (2) Inventory of pluvian's real gate:
  actions pinned by major tag (not digest), ESLint not type-aware,
  Stryker dev-only, CodeQL needs a public repo. (3) pluvian's `07` says
  Renovate runs weekly with `:pinDigests`; its `renovate.json` has
  neither (cadence is the app's setting).
- `docs/specs/00-05`: ADR (inherits pluvian's, with a precept-by-precept
  map: P1-P9, E1-E12, D1-D6, W1-W4), product overview (bet + measurement,
  positioning, two ramps), identity registry DSL (`vouch().by()`, enums,
  discriminated credential union, ROP validation), sources and checks
  (three sources, six checks, three outcomes with typed reasons, exit
  codes, CLI, `engyos.json`), phases (2: introspection, policy DSL, real
  escalation, aggregation; 3: builder; never-list), development workflow
  (TDD, test layers, the gate item by item, CI layout, subagents, skills
  to port, and where pluvian's doc and config disagree).
- `docs/ENGYOS.md`: four open questions struck through with resolutions.
- `docs/LESSONS.md`: first two own entries.
- Repo **public since 2026-12-01** (ahead of the first publish), after a
  sweep for emails, tokens, keys and absolute paths found none. Merge is
  squash-only with the head branch auto-deleted. Two rulesets created via
  API, mirroring pluvian's to the letter: `require-ci-on-main` (deletion
  and linear history on `refs/heads/main`) and `protect-release-tags`
  (deletion, update on `refs/tags/v*`). No bypass actors.
- PR `erkos-hq/engyos#1` merged 2026-12-01 as `3453635` (squash): the six
  specs, decisions, lessons and this log. `AGENTS.md` bootstrap now points
  at `docs/specs/` and records the standing rule about pluvian's precepts.

**Deferred / blocked:**
- Renovate: the app is installed on the org in **all repositories** mode
  since 2026-12-01 (it was "selected"). `renovate.json`, copied from
  pluvian, ships in the scaffold PR together with the first
  `package.json`, so no onboarding PR is opened.
- Status checks (`test`, `audit`, `semgrep`, `gitleaks`) join
  `require-ci-on-main` the day CI lands. CodeQL has nothing to scan until
  code exists; `codeql.yml` ships with the scaffold.
- npm: resolved as no-op; the `@erkos` scope ownership is the protection.
- Two open one-liners from the gate inventory (spec 05, last table):
  `:pinDigests` for actions, and type-aware ESLint. Both copy pluvian's
  config for now.

**Next resume step:**
- Read `docs/specs/03` §"The v0 slice" and `docs/specs/05` whole.
  Scaffold `packages/cli` from pluvian's layout: package.json, tsconfig,
  eslint, prettier, vitest (coverage floors), stryker, `.gitattributes`,
  `.gitleaks.toml` (allowlist the fixture paths), `renovate.json`,
  `ci.yml`/`codeql.yml`/`release.yml` with `working-directory:
  packages/cli`. Port the three subagents into `.zcode/agents/` and the
  three skills. Then TDD from `result/` and `vocabulary/` up.

## Session 1 addendum — 2026-12-02 — Renovate: all-repositories installs are born Silent

Written from the pluvian/erkos.dev session, not from a working session
here.

- **Completes "Deferred / blocked → Renovate" above:** the
  all-repositories mode does not make a repo deliver. Mend defaults that
  install mode to Silent (`dryRun=lookup`): no PRs and no issues. Seen on
  erkos.dev (status `onboarded`, a job that found updates, nothing on
  GitHub). Corrected in `spec 05` §Renovate; `DECISIONS.md` evidence
  entry 2026-12-02; `LESSONS.md` 2026-12-02.
- **Status semantics** (Mend docs, Job Scheduling): `new` = never ran;
  `onboarded` = onboarded, no Renovate PR merged yet, checked daily;
  `activated` = at least one Renovate PR merged, checked every 4h on the
  Community plan.
- ~~**PENDING USER:** in developer.mend.io, set "Dependency Updates
  (Renovate)" to active for engyos, or org-wide. engyos's own page was
  not checked; Silent is the expected default.~~ (done 2026-12-02: the
  user set Interactive on all three repos.)
- **Mend shows engyos as `failed` on the first job after Interactive is
  switched on, then `disabled` — both expected until the scaffold lands.**
  Job log of 2026-12-02: no `renovate.json` and 0 package files → Renovate
  result `no-package-files`, reported as `status: disabled, enabled: false`
  ("Repository has no package files - skipping", exit code 0; the hosted
  app runs with `onboardingNoDeps: disabled`, so no Configure Renovate PR
  is opened). Not a job error. A `disabled` repo is swept only monthly,
  so after the scaffold PR merges, check that the status moves off
  `disabled` and force a run from the dashboard if it does not.
- **Add to the scaffold PR's checklist:** after merge, confirm the
  "Dependency Dashboard" issue appears. If it does not, read the repo's
  "Dependency Updates (Renovate)" setting before anything else.
