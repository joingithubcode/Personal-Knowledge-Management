I'll start by reading the repo rules and the files involved in the findings.
Let me read the validation rules, a sibling note for tag format, and the related note for finding 8.
I've confirmed the findings. `connection-limits-guide.md` does not exist (only referenced in the note), and sibling notes use a YAML `tags:` list. Now I'll apply fixes 1–7. Finding 8 is explicitly optional (not a violation), so I'll evaluate it after.
Fixes applied. Let me verify the edits and load the validation skills.
Let me verify the note count in the folder and confirm the final state of the registration files.
All fixes are verified. Here is the report.

## Result
- File: `pkm/knowledge/Databases/connection-pooling.md`; `pkm/knowledge/Databases/INDEX.md`; `pkm/knowledge/Databases/SUMMARY.md`; `pkm/INDEX.md`
- Action: updated
- Summary: Repaired connection-pooling front matter, removed the broken link and unsourced claim, and synchronized all three registration counts to 11 notes.

## Validation
- `pkm-frontmatter-validate` (via `kb-frontmatter-validate`): required keys present; `status: complete` is an allowed value; `created: 2026-11-27` matches YYYY-MM-DD; `tags` is a 3-item lowercase list (`databases`, `performance`, `connections`) matching the tag pattern. Front matter valid for all fields addressed by the findings.
- `pkm-cross-link-check` (via `kb-cross-link-check`): 1 wiki link checked (`[[indexing-basics]]`) — resolves to an existing note; 0 broken links. The `connection-limits-guide` link is gone (confirmed no such file exists anywhere under knowledge/, research/, projects/, or ideas/).
- Registration check: Databases INDEX registry now has 11 entries, SUMMARY reads "11 notes.", root INDEX reads "— 11 notes"; glob confirms exactly 11 note files in the folder. Counts are consistent.

## Notes
No splits suggested. The only missing source was the unsourced "90%" claim, now replaced with the accepted marker `Not stated in the source`. Finding 8 was explicitly optional (a suggested back-link, not a violation per STANDARDS.md line 61) and indexing and connection pooling are distinct concepts, so no back-link was added to `indexing-basics.md`. Pre-existing and out of scope for FIX MODE: the `title` value is unquoted (STANDARDS.md §3 prefers quoted titles); left unchanged because it was not among the findings.

| # | Finding | Fixed (yes/no) | How |
|---|---------|----------------|-----|
| 1 | Invalid `status: done` | yes | Changed to `status: complete` (allowed value). |
| 2 | Missing `tags` key | yes | Added a 3-item lowercase list: databases, performance, connections. |
| 3 | Broken `[[connection-limits-guide]]` link | yes | Removed the link line; target confirmed nonexistent. |
| 4 | Invented "90%" claim | yes | Replaced with `Not stated in the source.` |
| 5 | Note absent from Databases INDEX | yes | Inserted `- connection-pooling — reusing open database connections across requests` alphabetically between codds-12-rules and database-transactions. |
| 6 | Databases SUMMARY count stale | yes | Changed `10 notes.` to `11 notes.` |
| 7 | Root INDEX Databases count stale | yes | Changed `— 10 notes` to `— 11 notes`. |
| 8 | Optional back-link in indexing-basics.md | no | Optional suggestion, not a violation; not genuinely relevant (distinct concepts), so no edit made per "fix only findings." |

## Escalation
ESCALATE: NONE
