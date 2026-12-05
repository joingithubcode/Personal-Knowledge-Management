I'll conduct a full review of the specified note and its registration. Let me start by examining the repository structure and the target file.
I have the target file and the governing AGENTS.md rules. Now let me read the validation rules, registration files, and load the cross-link-check skill.
Let me read the deferred cross-link-check skill, verify the link targets exist, and check the duplicate-detector skill.
`connection-limits-guide.md` does not exist — a broken link. Let me read the duplicate-detector skill, the `indexing-basics` note (for back-link and overlap checks), and check git status.
Let me confirm there is no variant of the missing link target anywhere in the vault before finalizing.
I have completed all 7 checks plus the explicitly in-scope registration review. Here is my report.

## Summary
Full review of `pkm/knowledge/Databases/connection-pooling.md` (an untracked/new note) and its registration in the Databases `INDEX.md`, Databases `SUMMARY.md`, and the root `pkm/INDEX.md` count. The note is atomic (18 lines, one concept), sits in the correct folder, contains no secrets/personal data, and has no duplicate elsewhere in the vault. However it has multiple high-severity defects: invalid and incomplete frontmatter, a broken wiki-link, and an invented universal statistic. Registration is also incomplete in all three in-scope files. Verdict: **revise**.

## Findings
| # | File | Check | Issue | Severity | Fix |
|---|------|-------|-------|----------|-----|
| 1 | `pkm/knowledge/Databases/connection-pooling.md` | 1 — Frontmatter | Line 3: `status: done` — invalid value. `validation.yaml` allows only `draft`, `active`, `complete`, `archived`. | high | Change to a valid status (e.g. `status: complete`). |
| 2 | `pkm/knowledge/Databases/connection-pooling.md` | 1 — Frontmatter | Lines 4–5: `created: 2026-11-27` then `---` — the required `tags` key is absent (all sibling notes in this folder carry `tags:`). | high | Add a `tags:` list of 2–5 lowercase tags. |
| 3 | `pkm/knowledge/Databases/connection-pooling.md` | 4 — Links | Line 18: `- [[connection-limits-guide]]` — target `connection-limits-guide.md` does not exist anywhere under knowledge/, research/, projects/, or ideas/ (confirmed by glob and grep). Broken link violation. | high | Remove the link or repoint it to an existing note. |
| 4 | `pkm/knowledge/Databases/connection-pooling.md` | 7 — Quality | Line 14: `Pooling cuts latency by 90% in every system.` — invented, unsourced universal claim; no source or reference is given. | high | Replace with the accepted marker `Not stated in the source`, or remove/qualify with a cited source. |
| 5 | `pkm/knowledge/Databases/INDEX.md` | Registration (in scope) | Line 54: `- codds-12-rules — the twelve relational tests` followed by line 55 `- database-transactions — units of work that commit or roll back` — no `connection-pooling` entry between them; the note is absent from the Note registry. | medium | Insert `- connection-pooling — <one-line description>` alphabetically between these two lines. |
| 6 | `pkm/knowledge/Databases/SUMMARY.md` | Registration (in scope) | Line 7: `10 notes.` — category count not updated for the new note. | medium | Change to `11 notes.` once the note is registered in the category INDEX. |
| 7 | `pkm/INDEX.md` | Registration (in scope) | Line 21: `- [Databases](knowledge/Databases/INDEX.md) — 10 notes` — root per-category count not updated. | medium | Change to `— 11 notes`. |
| 8 | `pkm/knowledge/Databases/connection-pooling.md` | 4 — Links (optional) | Line 17: `- [[indexing-basics]]` — target exists, but `indexing-basics.md` does not link back. Per `kb-cross-link-check`, this is a suggested back-link (optional), not a violation (STANDARDS.md line 61). | low | Optional: add a back-link in `indexing-basics.md` only if genuinely relevant. |

## Verdict
revise

## Escalation
ESCALATE: NONE
