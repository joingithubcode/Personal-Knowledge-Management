# INDEX — Databases

Registry and organizational plan for the Databases category in the knowledge
section.

## Category purpose

Durable knowledge about storing, querying, and managing data.

## Scope

Data models, querying, indexing, transactions, and database design.

Notes here follow the repository's atomic note rules and the standards in
DOCUMENTATION-STANDARDS.md.

## Naming rules

- Lowercase, hyphenated filenames under 60 characters, ending in .md.
- No spaces, uppercase, underscores, or dates at the start of a name.
- Titles in front matter and headings match the filename.
- Never use fake or example filenames.

## Note organization strategy

- One atomic note per topic; never merge topics.
- Register every note below, one line per note.
- Entries follow: `note-name — one-line description`.
- Sort entries alphabetically by note name.

## Tagging guidance

- Use 2 to 5 lowercase tags per note.
- Prefer existing tags over inventing new ones.
- Tag the topic, never the status or the index.

## Navigation policy

- README.md: category overview, purpose, and scope.
- AGENTS.md: working rules for this category.
- SUMMARY.md: category map and current note count.
- Keep this index in sync with SUMMARY.md and the repository INDEX.md.

## Related categories

- [System-Design](../System-Design/README.md)
- [Data-Structures](../Data-Structures/README.md)
- [DevOps](../DevOps/README.md)
- [Web-Development](../Web-Development/README.md)

## Note registry

- acid-properties — database transaction guarantees
- codds-12-rules — the twelve relational tests
- connection-pooling — reusing open database connections across requests
- database-transactions — units of work that commit or roll back
- entity-relationship-modeling — diagram-based database design
- indexing-basics — fast lookup structures
- normalization-1nf-2nf-3nf — removing redundancy in tables
- nosql-vs-sql — comparing data models
- primary-key-vs-foreign-key — row identity and references
- query-optimization-basics — making queries fast
- sql-joins-types — combining tables by keys
