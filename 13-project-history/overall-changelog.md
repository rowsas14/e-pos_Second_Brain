---
title: "Overall Changelog"
folder: "13-project-history/"
document_type: "project-history"
status: "active"
owner: "product-engineering"
last_reviewed: "2026-04-27"
tags:
  - changelog
  - project-history
  - unified-commerce
  - frontend
  - caching
---

# Overall Changelog

## Purpose

This file records project-level documentation and implementation changes across the Unified E-POS + E-Commerce 2nd Brain.

Feature-level bugs, fixes, and changes should be recorded inside the related feature `feature-history.md` file first.

---

## Change Log

| Date | Change Type | Module | Feature | Summary | Impact |
|---|---|---|---|---|---|
| 2026-04-27 | Documentation | Backend | PostgreSQL Caching Strategy | Added backend caching strategy for tenant-safe PostgreSQL distributed caching, cacheable areas, invalidation rules, and Clean Architecture placement. | Backend / Data / API / AI IDE |
| 2026-04-27 | Documentation | Frontend | Frontend Caching Rules | Added frontend caching rules for TanStack Query server-state cache, IndexedDB offline POS storage, and Zustand workflow state boundaries. | Frontend / POS / Offline / AI IDE |

---

## Changelog Rules

- Keep entries short.
- Do not write full release notes here.
- Do not duplicate feature-level history.
- Link to feature history or architecture docs when useful.
- Use this file as a project-level index of important changes.
