---
title: "repository-pattern"
status: draft
created: 2026-12-14
updated: 2026-12-14
tags:
  - software-engineering
  - design
  - data-access
related:
  - clean-architecture
  - solid-principles
  - django-basics
  - design-patterns-overview
---

# repository-pattern

## Purpose

Explain the Repository pattern: a collection-like interface that mediates
between the domain and data mapping layers.

## Context

Domain code should express business concepts, not database mechanics. The
Repository pattern puts persistence behind an interface that behaves like an
in-memory collection, so domain objects can be added, removed, and queried
without knowing how storage works. In Clean Architecture that interface
belongs to the inner circle; see [[clean-architecture]].

## Main Notes

- Definition: the repository mediates between the domain and data mapping
  layers using a collection-like interface for accessing domain objects.
- Clients build query criteria or specifications and submit them to the
  repository.
- Objects are added and removed as from a simple collection, while
  encapsulated mapping code does the database work.
- Benefits: less duplicate query logic, a more object-oriented view of
  persistence, and a clean one-way dependency from domain to data mapping.
- In Clean Architecture the repository interface lives in the inner circle
  and its implementation in the outer circle; see [[clean-architecture]] and
  [[solid-principles]] for dependency inversion.
- Contrast with the Active Record style, where the domain object loads and
  saves itself; a repository keeps persistence outside the domain object.
- For an ORM example, see [[django-basics]].
- Trade-off: an extra layer adds code; for simple CRUD it can be unnecessary.

## References

- Martin Fowler, "Patterns of Enterprise Application Architecture";
  Repository pattern by Edward Hieatt and Rob Mee.

## Related Notes

- [[clean-architecture]]
- [[solid-principles]]
- [[django-basics]]
- [[design-patterns-overview]]

## Tags

This note is tagged in the front matter as software-engineering,
design, data-access.

## Review History

- 2026-12-14: Created as a draft.
