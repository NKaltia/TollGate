# Course deliverables tracker

Supervisor: Dr. Yair Even-Zohar. Update this file whenever a deadline or status changes.

Status: ⬜ not started · 🟡 in progress · ✅ submitted

| # | Deliverable | Format | Deadline | Repo location | Status |
|---|-------------|--------|----------|---------------|--------|
| 1 | GitHub repo with all documents reachable | Repo | Week of 18.11.2026 | this repo | ✅ |
| 2 | Project definition / one-page proposal | Doc | By class 2 | `docs/01-project-definition.md`, `docs/one-pager/` | ✅ v1 submitted; one-pager approved by supervisor (30.11.2026); 🟡 01 v2 rewritten for routing (Dec 2026) |
| 3 | Evidence review: research + existing solutions (2–5 pages) | Doc | By class 4 | `docs/02-evidence-review.md` | ✅ v1 submitted; 🟡 v2 rewritten for routing (Dec 2026) |
| 4 | First meeting with supervisor | Meeting | Week of 18.11.2026 | — | ✅ held 28.11.2026 (focus moved to routing) |
| 5 | Project analysis (personal meeting) | Meeting | TBD | — | ⬜ |
| 6 | **Requirements: testable MVP scope** (2–4 pages) | Doc | **By class 6** (date TBD) | `docs/04-requirements.md` | 🟡 v2 for the routing focus and reduced scope (Dec 2026), 4 pages |
| 7 | **Detailed design: one feature end to end** (5–10 pages, keep current) | Doc | **By class 8** (~2026-12-16, est.) | `docs/05-detailed-design.md` | 🟡 v1 for the routing focus (Dec 2026); ADR-0004/0005 added |
| 8 | **Initial code link in GitHub: a runnable version** | Code | **By class 10** (~2026-12-30, est.) | this repo | ⬜ |
| 9 | 30-minute presentation (10–25 slides + demo) and peer reviews | Talk | Classes 11–13 | — | ⬜ |
| 10 | Final submission and oral exam | All | Next semester | — | ⬜ |

## Notes

- Lesson 06 (Git lab) has no document to submit. The workflow is in `CONTRIBUTING.md`: branches, PRs with a template, review, revert.

- **Grading baseline (lesson 01):**
  - 10% each: review and alternatives, requirements, design, oral presentation, peer review, oral exam;
  - 25%: final submission;
  - 5% each: methodology, creativity, use of advanced R&D tools.

  The lecturer may adjust the weights per project. Documents must be in English; the oral presentation may be in Hebrew.
- **Final project must deliver:**
  - a runnable implementation in GitHub with setup instructions and examples;
  - a report connecting problem, evidence, requirements, design and results;
  - evidence of quality (tests or evaluation results, limitations, a repeatable demo);
  - the presentation and the oral exam.

- Evidence review (lesson 02) must include: scope and search approach; findings by theme; evidence table (source, evidence, limitation, implication); synthesis; contribution and baseline; implications and limitations; verified references. Exit check: *which project decision changed because of the evidence?*

- Classes are weekly on Wednesdays; class 7 is on 2026-12-09. The dates of classes 8 and 10 above are estimates: confirm them and check for holiday breaks.
- Requirements submission must include: scope and stakeholders (users, core journey, exclusions); prioritized requirements with stable IDs and acceptance criteria; measurable quality requirements and justified constraints. Exit check: *can someone else tell whether the core requirement passes?*
- Detailed design must include: architecture, data, the important interaction (normal flow and one failure path); interfaces, error behaviour, justified technical choices (ADRs); how the design supports acceptance tests or experiments. Exit check: *where does the most important requirement become executable behaviour?*
