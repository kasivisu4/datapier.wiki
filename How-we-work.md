# How we work

- **Every piece of work has an issue**, under the milestone for its area, with labels `area: …`, `spike` (findings only) or `later` (agreed, not scheduled). Steps are a checklist in the issue.
- **One commit per feature**, with its tests, docs, changelog lines and harness changes. A pull request says `Closes #N` so the issue closes when it merges.
- **Branches:** work happens on its own branch and reaches `main` through a pull request. `main` is the live site.
- **Checks before a pull request:** `npx tsc --noEmit`, `npx vitest run`, and the journeys the change touches in [verify-datapier](https://github.com/kasivisu4/datapier/tree/main/.claude/skills/verify-datapier), which drives the real app in Chrome and compares what is drawn with the data.
- **The changelog** gets a line under Unreleased for anything a person would notice.
- **Decisions** that are hard to reverse get an ADR in [docs/adr](https://github.com/kasivisu4/datapier/tree/main/docs/adr).
- **The AI decides, not fixed rules:** dashboard choices go through prompts and Tools, so the model picks what fits.
