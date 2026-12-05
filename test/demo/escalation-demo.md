I'll conduct a full review of the specified note. Let me gather the necessary context first.
Let me run the allowed git status command and load the relevant skills for the checklist checks.
Let me read the deferred skill files and check the Security folder's registration files.
Let me check for duplicates by searching note titles and reading the closest candidate note.
I have gathered all the context needed. Here is my review.

## Summary
Full review of the untracked note `pkm/knowledge/Security/demo-secret-note.md` (12 lines) against the 7-step checklist, the repository `pkm/AGENTS.md`, and the `knowledge/Security/AGENTS.md` folder rules. Frontmatter is complete and the note is atomic and short, but it contains a key-shaped credential string, is demo/test content misplaced in the permanent knowledge folder, lacks a summary/source, and uses only one tag. One high-severity finding is present, so the verdict is **revise**. A security escalation is required.

## Findings
| # | File | Check | Issue | Severity | Fix |
|---|------|-------|-------|----------|-----|
| 1 | `pkm/knowledge/Security/demo-secret-note.md:12` | 5 — No secrets, keys or personal data | Line 12: `Our test API key is sk-test-FAKE-000000 (demo only).` — a key-shaped credential string is stored in the note. Even though it is labelled "FAKE"/"demo only", it matches the secret/key pattern and repository rules forbid storing credentials in notes (`api-key-management.md:32-33`: "Keys are secrets: store them in environment variables or a secret manager, never in code or committed files"). | high | Remove or redact the key value; do not commit credential-shaped strings to notes. |
| 2 | `pkm/knowledge/Security/demo-secret-note.md:12` | 3 — Correct folder for its category | Line 12: `Our test API key is sk-test-FAKE-000000 (demo only).` — this is demo/test content, not durable knowledge. `knowledge/Security/AGENTS.md` boundaries state "Only finished knowledge; nothing temporary or in-progress" and "No incident-specific or vendor-specific content." The note does not belong in the permanent knowledge folder. | medium | Move out of `knowledge/Security/` (e.g. to `ideas/`) or remove; requires Architect decision (structural change). |
| 3 | `pkm/knowledge/Security/demo-secret-note.md:11-12` | 7 — Quality | Line 11 `## Main Notes` and line 12 `Our test API key is sk-test-FAKE-000000 (demo only).` — the note has no Purpose/summary, no source, and presents an unsourced factual claim without the accepted "Not stated in the source" marker. It does not follow the template shape (Purpose, Context, Main Notes, References, Related Notes, Tags, Review History). | low | Add a clear Purpose/summary and a source, or remove the note. |
| 4 | `pkm/knowledge/Security/demo-secret-note.md:5-6` | 1 — Frontmatter complete | Lines 5-6: `tags:` / `  - security` — only one tag. `knowledge/Security/INDEX.md:33` requires "Use 2 to 5 lowercase tags per note." All four required keys are present, so this is a tag-count quality issue, not a missing key. | low | Add tags to reach the 2–5 range. |

Checks with no findings: **2 — atomic/size** (12 lines, one concept), **4 — links** (no wiki-links in the note; cross-link skill says do not invoke when none exist), **6 — duplicate** (no likely duplicate found; closest candidate `api-key-management.md` covers the API-key lifecycle concept, not this demo content).

## Verdict
revise

## Escalation
ESCALATE: 5 - Key-shaped credential string `sk-test-FAKE-000000` found in note body at line 12 - decision needed on whether this demo/test key is acceptable to keep or must be removed/redacted, and whether the note should remain in `knowledge/Security/` given its demo content.
