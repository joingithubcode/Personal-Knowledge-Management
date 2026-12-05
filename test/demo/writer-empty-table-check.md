I'll start by reading the governing rules and the target note, plus the referenced standards and template.
Bash is restricted. I'll use the dedicated tools for exploration.
Let me examine sibling notes for conventions and the validation rules before making changes.
Let me check the validation rules and how other `complete` notes record their Review History.
Let me look at the review/test materials for guidance on status transitions and any specific expectations for this note.
Let me check the working tree state and look for any recorded date for this note's completion.
Let me review the modified review-agent files to understand the exact expectations behind these findings.
I have all the context I need. Now I'll apply the three fixes. None of the findings carry an ESCALATE line, so all three will be fixed.
Now I'll run validation. Let me load the required validation skills and run the repo validator.
## Result
- File: pkm/knowledge/Databases/connection-pooling.md
- Action: updated
- Summary: Fixed the unquoted title, added the four missing sections in required order with a recorded status transition, and normalized the H1 to the filename.

## Validation
- `pkm-frontmatter-validate` (kb-frontmatter-validate): front matter valid — `title: "connection-pooling"` is quoted and matches the filename; `status: complete` is allowed; `created: 2026-11-27` is YYYY-MM-DD; tags are a valid lowercase list.
- `pkm-cross-link-check` (kb-cross-link-check): 1 link checked — `[[indexing-basics]]` resolves to the existing `pkm/knowledge/Databases/indexing-basics.md`; 0 broken links.
- `python3 pkm/scripts/validate.py`: PASS structure checks; 128 notes checked, 0 violations found.
- Section order verified against STANDARDS.md line 13: front matter, H1, Purpose, Context, Main Notes, References, Related Notes, Tags, Review History. File is 34 lines (under the 100-line limit).

## Notes
| # | Finding | Fixed (yes/no) | How |
|---|---------|----------------|-----|
| 1 | Unquoted `title` | yes | Changed `title: connection-pooling` to `title: "connection-pooling"`. |
| 2 | Missing Context/References/Tags/Review History and unrecorded transition | yes | Inserted `## Context`, `## References`, `## Tags`, `## Review History` in the required order; recorded the draft→complete transition in Review History. |
| 3 | Readable H1 instead of filename H1 | yes | Changed `# Connection Pooling` to `# connection-pooling`, matching the category convention. |

- No splits suggested; the note remains one concept and is well under the line limit.
- Missing sources: the note has no stated source, so `## Context` and `## References` are marked "Not stated in the source" per the facts-only rule. The exact date of the draft→complete transition is not recorded anywhere in the repo; Review History uses the note's only known date, `created: 2026-11-27`, as the basis for both entries. No `updated:` key was added because that change is outside the listed findings.

## Escalation
ESCALATE: NONE
