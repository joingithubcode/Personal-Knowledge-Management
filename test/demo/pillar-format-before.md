[0m
> pkm-review-format · hy4-flash-free
[0m
I'll review the specified file. Let me load the required skills and read the file in parallel.
[0m→ [0mSkill "pkm-cross-link-check"
[0m→ [0mSkill "pkm-frontmatter-validate"
[0m→ [0mRead pkm/knowledge/Databases/connection-pooling.md
Let me read the deferred target skills and check the link targets.
[0m→ [0mRead pkm/.opencode/skills/kb-frontmatter-validate/SKILL.md
[0m✱ [0mGlob "**/*.md"[90m in pkm · 100 matches[0m
[0m→ [0mRead pkm/.opencode/skills/kb-cross-link-check/SKILL.md
[0m✱ [0mGlob "**/indexing-basics.md"[90m in pkm · 1 match[0m
[0m✱ [0mGlob "**/connection-limits-guide.md"[90m in pkm · 0 matches[0m
[0m✱ [0mGlob "**/Databases/*.md"[90m in pkm · 15 matches[0m
Let me check whether the two link targets exist and read the validation rules.
[0m→ [0mRead pkm/validation.yaml
Let me verify the title convention against a sibling note to avoid inventing a finding.
[0m→ [0mRead pkm/knowledge/Databases/indexing-basics.md[90m [limit=12][0m
## Pillar
Format

## Findings
| # | File | Quote | Issue | Severity (high/medium/low) | Fix |
|---|------|-------|-------|---------------------------|-----|
| 1 | pkm/knowledge/Databases/connection-pooling.md | `---` (line 5, closing frontmatter delimiter) | Required key `tags` is absent from the frontmatter block (lines 1–5 contain only title, status, created) | high | Add a `tags:` list with 1–5 lowercase, hyphenated tags |
| 2 | pkm/knowledge/Databases/connection-pooling.md | `status: done` (line 3) | Invalid status value; allowed values are draft, active, complete, archived | high | Change to an allowed value (e.g. `status: complete`) |
| 3 | pkm/knowledge/Databases/connection-pooling.md | `- [[connection-limits-guide]]` (line 18) | Broken link: no `connection-limits-guide.md` exists under knowledge/, research/, projects/, or ideas/ | high | Create the target note or remove/replace the link with an existing note |
| 4 | pkm/knowledge/Databases/connection-pooling.md | `title: connection-pooling` (line 2) | Title is not a quoted string, contrary to kb-frontmatter-validate Step 4 and the sibling-note convention (`title: "indexing-basics"`) | low | Quote the value: `title: "connection-pooling"` |

## Escalation
ESCALATE: NONE
PILLAR VERDICT: FAIL
