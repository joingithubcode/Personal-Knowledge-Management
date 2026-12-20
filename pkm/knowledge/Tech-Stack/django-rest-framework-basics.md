---
title: "django-rest-framework-basics"
status: active
created: 2026-12-14
updated: 2026-12-14
tags:
  - django
  - rest-api
  - framework
  - python
related:
  - rest-api-basics
  - cors-basics
  - jwt-authentication
  - oauth2-basics
  - api-key-management
  - query-optimization-basics
---

# django-rest-framework-basics

## Purpose

Explain Django REST Framework as a toolkit for building web APIs on top of
Django.

## Context

Django REST Framework is a library that extends Django with API-specific
tools: serializers, viewsets, routers, authentication and permission classes.
It turns Django models and views into web APIs (JSON for clients, plus a
browsable HTML renderer) while keeping the conventions of the underlying
framework. Which components are available and how they are configured depends
on the release; version-specific detail is not verified in this note.

## Main Notes

- Serializers convert model instances and other complex data into primitives
  that can be rendered as JSON, and validate incoming data.
- ViewSets group related request handlers, and routers generate the URL
  patterns for them, reducing repeated route declarations.
- Authentication classes identify the caller; permission classes decide
  whether that caller may perform an action. Identification and authorization
  are separate concerns.
- Built-in authentication classes are `BasicAuthentication`,
  `TokenAuthentication`, `SessionAuthentication` and
  `RemoteUserAuthentication`; defaults are set with
  `DEFAULT_AUTHENTICATION_CLASSES`.
- Pagination, filtering and throttling are provided as configurable
  components instead of application-specific code.
- The browsable API gives human-friendly HTML output for each resource, with
  forms for POST, PUT and DELETE, produced by `BrowsableAPIRenderer`; schema
  generation is a separate developer convenience.
- Query efficiency still matters: serializer depth and access to related
  fields can produce many database queries, so profiling is required. No
  universal performance figure applies.

## References

- Django REST Framework authentication documentation (official DRF docs).
- Django REST Framework browsable API documentation (official DRF docs).
- Version numbers and release-specific behavior: unknown, not verified.

## Related Notes

- [[rest-api-basics]]
- [[cors-basics]]
- [[jwt-authentication]]
- [[oauth2-basics]]
- [[api-key-management]]
- [[query-optimization-basics]]

## Tags

This note is tagged in the front matter as django, rest-api, framework,
python.

## Review History

- 2026-12-14: Created as a draft from the knowledge template.
- 2026-12-14: Fixed review findings; added official doc references.
- 2026-12-14: Status changed from draft to active. Reviewed and confirmed by the Architect.
