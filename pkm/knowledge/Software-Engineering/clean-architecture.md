---
title: "clean-architecture"
status: draft
created: 2026-12-14
updated: 2026-12-14
tags:
  - software-engineering
  - architecture
  - design
related:
  - web-application-architecture
  - repository-pattern
  - solid-principles
  - design-patterns-overview
  - monolith-vs-microservices
---

# clean-architecture

## Purpose

Explain the Clean Architecture's central rule: source code dependencies
point inward, so business rules stay independent of frameworks, UI, database,
and external agencies.

## Context

Software is easiest to change when its business rules do not depend on
replaceable details such as a web framework or a database. This note covers
the dependency direction Clean Architecture prescribes. It does not restate
the generic presentation, application, and data layer list; see
[[web-application-architecture]] for that layering. This note is about which
way dependencies point.

## Main Notes

- The Dependency Rule: source code dependencies point only inward; inner
  circles never name anything in outer circles.
- Circles from inside out: Entities (enterprise-wide business rules), Use
  Cases (application-specific rules that orchestrate entities), Interface
  Adapters (controllers, presenters, gateways that convert data between
  internal and external formats), and Frameworks and Drivers (database, web
  framework, devices; mostly glue code).
- The circles are schematic; more layers are allowed.
- Crossing a boundary: control may flow outward, but the inner circle defines
  an interface that the outer circle implements (dependency inversion).
- Only simple data structures cross boundaries (DTOs, plain structs, function
  arguments), not entities or database rows.
- It unifies earlier ideas: Hexagonal / Ports and Adapters (Alistair
  Cockburn), Onion Architecture (Jeffrey Palermo), BCE (Ivar Jacobson), and
  DCI.
- Goals: independent of frameworks, UI, database, and external agencies;
  business rules testable without UI, database, or web server.

## References

- Robert C. Martin, "The Clean Architecture" (blog post, 2012).
- Robert C. Martin, "Clean Architecture" (book).

## Related Notes

- [[web-application-architecture]]
- [[repository-pattern]]
- [[solid-principles]]
- [[design-patterns-overview]]
- [[monolith-vs-microservices]]

## Tags

This note is tagged in the front matter as software-engineering,
architecture, design.

## Review History

- 2026-12-14: Created as a draft.
