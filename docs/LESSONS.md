# engyos — Lessons

Two-sided memory: KEEP (do again) / AVOID (don't repeat). Append as
events happen. ~~Pre-design: empty by design — the pluvian LESSONS carry
the inherited scars until this repo earns its own.~~ (2026-12-01: first
own entry below; pluvian's still apply.)

---

## 2026-12-01 — design — Session 1: grill first, measure the bet, read the precedent

**KEEP** (do again):
- Grilling with clickable multiple-choice cards plus a fact-finding sub-agent in parallel: 25 decisions in one session, each appended to DECISIONS.md the moment it was made, none reconstructed later.
- Measure the founding bet on real data before designing the sources. The local inventory (structure only, values redacted) showed the "agent credentials are legible as text" bet holds for CI and fails for the laptop agent; that inverted the slice order (CI first) and made the process-environment source non-negotiable. Same move as pluvian's v0 corpus, one day earlier.
- Redaction by construction in the sub-agent prompt (`jq 'keys'`, `walk` to `<redacted>`), so secret values never reached the context.

**AVOID** (don't repeat):
- Designing a sibling DSL from memory of the precedent. The defaults proposed at confirmation ("fiador as a typed free string", "scope as free strings") contradicted pluvian's "no bare strings" rule, which lives in a spec not yet read that session. Read the predecessor's spec before proposing vocabulary; the user caught it.
- Chaining shell commands with `&&` when one lookup is allowed to fail (a missing root `package.json` killed the rest of the chain). Same family as pluvian's `grep -c` zero-match trap.

## 2026-12-01 — gate — the real config beat the docs

**KEEP** (do again):
- Inventory the predecessor's actual config files before writing the sibling's workflow spec. pluvian's docs say "digest-pinned actions" and "type-aware lint"; its config pins by major tag and has no `project` in `eslint.config.js`. Copying from prose would have encoded two things that are not enforced.
- The same pass found what a copier would forget: fixtures with fake secrets need `.gitleaks.toml` allowlists, `npm install` not `npm ci`, CodeQL needs a public repo, Stryker is dev-only with no threshold.

**AVOID** (don't repeat):
- Naming a tool in an agent's description that the repo does not install (pluvian's `code-quality` frontmatter names `eslint-plugin-security`). Copy installed tools, not descriptions.
- Carrying a summary line from the predecessor's spec into the sibling's spec without opening the file it describes. "Weekly" came from pluvian's `07`, not from its `renovate.json`, which has no schedule. The inventory had the file; the spec quoted the doc.

## 2026-12-02 — Renovate — "all repositories" installs are born Silent

**KEEP** (do again):
- Before writing "covered without activation" about a third-party install mode, open the vendor's doc for that mode. Mend defaults "All repositories" installs to Silent (`dryRun=lookup`) so that each repo's admin opts in. The first Renovate check for any erkos repo is the dashboard's "Dependency Updates (Renovate)" setting, not the Dependency Dashboard issue. Found on erkos.dev after its config sat two days with no issue and no PRs; full writeups in erkos-dev and pluvian `docs/LESSONS.md` (2026-12-02).

**AVOID** (don't repeat):
- Recording a consequence that was never observed. "Engyos e todo repo futuro ficam cobertos sem ativação manual" (DECISIONS 2026-12-01) and "so nothing needs activating per repo" (spec 05) went into the docs the day the mode changed, before any new repo had run under it. Same family as the "weekly" line above: a claim about Renovate copied from intent instead of from the vendor's behavior.
