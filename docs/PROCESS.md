# How We Work (Spec-Driven)

Human roles: **PO** (product owner), **Tech Lead**, **QA**. Right now one person plays all three. AI does the rest.
Unit of work = a **feature** `Fxxx-short-name`. Each feature belongs to one phase in [PLAN.md](PLAN.md) and links to requirement IDs in the SRS.

## Pipeline
| # | Step | AI does | Approved by | File | Go back when |
|---|---|---|---|---|---|
| 1 | Specify | Writes the spec from the PO's idea | **PO** ⛔ | `spec.md` | — |
| 2 | Clarify | Asks about unclear points (max 5 per round, multiple choice when possible) | PO answers | `spec.md` § Clarifications | — |
| 3 | Plan | Chooses how to build it; writes an ADR for big decisions | **Tech Lead** ⛔ | `plan.md` | — |
| 4 | Checklist | Writes questions to check the spec (complete? clear? measurable? testable?) | **QA** ⛔ | `checklist.md` | Gaps → **2** |
| 5 | Tasks | Splits the work (each task ≤ ~half a day, with ID and dependencies) | — | `tasks.md` | — |
| 6 | Analyze | Checks that spec, plan and tasks match (missing / extra / conflicting) | — | `tasks.md` § Analysis | Spec gap → **2**; plan/task gap → fix |
| 7 | Test | Writes tests from the spec (acceptance + unit + performance budget) | **QA** ⛔ → **lock** | `tests/…` + `tests.lock` | — |
| 8 | Implement | Writes code until all tests pass. **Never edits locked tests** | — | code | — |
| 9 | Converge | Compares code to the spec, requirement by requirement | — | `converge.md` | Gaps → **8** |

⛔ = AI **stops and waits** for approval. It does not move on by itself.

## Rules
- Folders: `specs/Fxxx-name/{spec,plan,checklist,tasks,converge}.md`.
- Top of each file: `status: draft | approved` · `approved_by:` · `date:`.
- **Test lock:** `tests.lock` stores the SHA-256 of each approved test file. CI fails if a test changes but the lock does not. To change a test, go back to step 7 and get QA approval again.
- The spec says **what and why**. The plan says **how**. Do not mix them.
- Every requirement in a spec has an ID and a measurable pass condition. Converge checks each ID.
- **Language:** all repo content (code comments, docs, specs, reports, metrics, commit messages) is in simple, clear English.

## 10. Save tokens (required)
- **Edit in place.** Do not rewrite a whole file to change one part.
- **Read only what you need.** Use grep or line ranges. Do not re-read a file that is already in context.
- **Short answers.** Say which files changed and give a summary of 5 lines or less. Do not repeat what is already in the files.
- **Filter command output.** Show only errors, last lines, or a summary.
- **Web research** only when a decision needs it. Batch searches. Save results in `RESEARCH.md` so we never search twice.
- **No subagents** unless the PO asks.
- **Batch questions** into one round. No drip-feeding.
- Keep templates and docs **short**. Tables over paragraphs. Do not repeat content across files; link instead.
