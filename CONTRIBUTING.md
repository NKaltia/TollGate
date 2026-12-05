# Working agreement

Tollgate is a solo project, but it follows a team workflow (course lesson 06). Claude Code plays the reviewing partner (see `CLAUDE.md`).

## Branches

- **`main` is always runnable.** Nothing goes into `main` without a pull request.
- **One short branch per focused change.** Name it after the kind of change:
  - `feat/…` for features, e.g. `feat/provider-retries`;
  - `fix/…` for bug fixes;
  - `docs/…` for documentation;
  - `spike/…` for throwaway experiments;
  - `chore/…` for tooling.
- Keep a branch small enough to review in one sitting: ideally one requirement or one part of one.

## Commits

- Before every commit, check what you are recording with `git status` and `git diff`.
- Add files explicitly (`git add path/to/file`), not blindly.
- Write messages in the Conventional Commits format: `feat: add retry with jittered backoff`, `fix: …`, `docs: …`, `test: …`, `refactor: …`, `chore: …`.
- AI assistance is disclosed with a `Co-Authored-By:` trailer. Links to private AI chat sessions are not added to commits or PRs.

## Pull requests

Every PR uses the template in `.github/pull_request_template.md`:
- **Purpose:** the need or requirement it addresses;
- **Change:** the behaviour and the important decisions;
- **Evidence:** what was checked, and the limitations;
- **Review request:** what the reviewer should look at.

## Review

Review happens on three levels:
1. **Every PR: automatic review** by the Claude GitHub App. It runs on every PR, and its comments are in English. It gives advice; it is not a gate.
2. **CI is the gate.** `main` accepts a merge only when lint and tests are green.
3. **End of every milestone: a deep review and an interview** with Claude Code as mentor (`CLAUDE.md`, `docs/NEXT_STEPS.md` §D).

Rules:
- Read every review comment. Either address it with a new commit on the branch, or reply with the reason you don't change it.
- Never merge on autopilot.
- Merge only when CI is green and every comment is resolved. GitHub does not let you approve your own PR; the merge itself is the author's decision.
- Keep PRs small: one task, ideally 100–300 changed lines.
- Discuss 🔴 parts with the mentor **before** coding them, not only at the milestone review.
- After merging, sync locally: `git switch main && git pull`.

## Recovery

- A mistake that is already on `main` is undone with **`git revert <commit>`**: a new commit that reverses the old one. History stays understandable, and nothing shared is rewritten.
- `git reset --hard` and force-pushing are never used on `main`.
- A secret committed by mistake is **rotated first**, then removed. `.gitignore` does not erase history.

## Repository hygiene

| Track | Keep out |
|---|---|
| Source, tests, setup instructions | `.env` and any keys, tokens or passwords |
| `package.json` and the lockfile | `node_modules/`, `dist/`, `coverage/`, generated reports |
| `.env.example` with harmless values | Large datasets and response matrices (only small fixtures are committed; see `datasets/README.md` when it exists) |
