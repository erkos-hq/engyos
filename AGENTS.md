# engyos — working conventions

/engyos — identity governance for AI agents (ἔγγυος, "guarantor").
The one who stands behind another's identity. erkos tool #2.

## Session bootstrap

No `npm run context` yet (pre-code). At session start:

```bash
git log --oneline -5                  # where we are
git rev-parse --short HEAD origin/main 2>/dev/null   # drift check
```

Then read, in order:
- `docs/ENGYOS.md` — the seed: identity and founding direction (history)
- `docs/specs/00-05` — the design. Start at `00`: the ADR with pluvian's
  precepts, then overview, registry DSL, sources and checks, phases,
  development workflow
- `docs/SESSION_HANDOFF.md` — rolling state log (append; never delete)
- `docs/DECISIONS.md` — non-obvious choices, one-liners, append as made
- `docs/LESSONS.md` — two-sided KEEP/AVOID, append as events happen

## Culture (inherited from pluvian — see that repo for the worked examples)

- Decisions and lessons are appended WHEN the event happens, not at session end.
- Memory files are append-only; supersede with strikethrough + date.
- Specs live in `docs/specs/` (pluvian's pattern). Standing rule: every
  pluvian precept (DSL, engine, distribution, workflow) applies here; the
  map is `docs/specs/00`. Check it before touching vocabulary, pipeline
  or gate.
- Brand: slash product, blue `#64B5F6`, Red Hat Display + JetBrains Mono.
  Wordmarks/assets via erkos-dev `brand/` generators (glyph-path pipeline).
- PRs for everything that lands on main; squash; conventional commits.
- Naming screens candidates through PT/EN phonetics (the "malurus/mal" story).

## Sibling repos

- `~/projects/pluvian` — tool #1. Engine/CI/release conventions to copy.
- `~/projects/erkos-dev` — brand + site. DESIGN.md is the brandbook.
