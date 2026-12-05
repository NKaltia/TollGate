# Next steps and working checklists

The living to-do list of the project. **Claude Code reads it at the start of every session** (see `CLAUDE.md`). It reminds Nikita of open items, checks that the agreed workflow is followed, and ticks items off here when they are done, through a PR like any other change.

Current milestone: **M0** (`ROADMAP.md`). Class-10 target: a walking skeleton (`ROADMAP.md`, M3). Supervisor topics: private Notion page. Last updated: 2026-12-05 (spikes reordered).

## A. One-time setup (before or with the first code PR)

- [x] `main` accepts merges only when CI is green (branch protection / ruleset): set up by Nikita.
- [ ] Clone the repository locally and open it in Cursor and in Claude Code.
- [ ] `gh auth login` in the terminal, so Claude Code can read PRs and post comments.
- [ ] Run `/install-github-app` in Claude Code: install the Claude GitHub App, store the token as a **repository secret** (never in a file), and add the review workflow.
- [ ] Configure the automatic review:
  - it runs on every PR (opened and updated);
  - it writes its comments in English;
  - it reviews against `docs/04-requirements.md`, `docs/05-detailed-design.md` and `CONTRIBUTING.md`.
- [ ] Check the full cycle on a tiny PR: CI runs, Claude posts a review, and merge is blocked until CI is green.
- [ ] Confirm the estimated class dates in `COURSE_DELIVERABLES.md` (classes are weekly on Wednesdays; class 7 is on 2026-12-09) and check for holiday breaks.

## B. M0: spikes and skeleton (in this order)

Spikes are short, time-boxed checks. Their code may be thrown away; the **result is written down** in `CONTEXT.md` or an ADR.

- [ ] Plan the skeleton with the mentor: modules, folders, tooling. Discuss before writing code.
- [ ] Repository skeleton: TypeScript strict, ESLint and Prettier, Vitest, Docker Compose with PostgreSQL + pgvector, `.env.example`, a GitHub Actions CI with lint and tests.
- [ ] Spike 1: one OpenRouter call. Do token usage and cost fields come back?
- [ ] Spike 2: a mini-matrix of about 50 cases × 2–4 candidate models: cost per case, the accuracy gap, and the variance needed to size the experiment. Possibly 2–3 datasets. Choose the model pair and the dataset.
- [ ] Spike 3: Jev latency from Israel and a first routing question.
- Spikes 4 (pgvector) and 5 (AI Second Brain endpoint) moved to M3, right before kNN and R9 (`CONTEXT.md`, 2026-12-05).
- [ ] Decide the open questions the spikes answer (`CONTEXT.md` → Open questions).
- [ ] M0 milestone review and interview with the mentor; update the learning log.

## C. Checklist for every PR

1. **Before coding:** is this task in the current milestone? For 🔴 parts, has the approach been discussed with the mentor?
2. **Branch:** a short branch named after the task (`feat/…`, `fix/…`, `docs/…`, `spike/…`, `chore/…`). One task per PR, ideally 100–300 changed lines.
3. **Before every commit:** run `git status` and `git diff`, add files explicitly, and write the message in the Conventional Commits format.
4. **PR:** fill in the template (Purpose, Change, Evidence, Review request).
5. **Review:** read every comment from the automatic Claude review. For each one, either push a fixing commit or reply with the reason you don't change it. **Never merge without reading the review.**
6. **Merge** only when CI is green and every comment is resolved. Then run `git switch main && git pull` and delete the branch.

## D. Checklist for the end of every milestone

1. The "done when" condition from `ROADMAP.md` is met and shown in a short demo.
2. Deep review with Claude Code of everything written in the milestone, against the requirements, the design and the invariants.
3. Milestone interview on the 🔴 topics (one question at a time).
4. The learning log is updated, including the topics to repeat.
5. ADRs and `CONTEXT.md` are updated for the decisions made. This file moves to the next milestone.
