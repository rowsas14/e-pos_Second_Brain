---
title: Metadata Template
owner: Documentation / Architecture
status: ready
last_reviewed: 2026-04-25
tags:
  - templates
  - metadata
  - documentation-rules
---

# Metadata Template

## Purpose

Use this template at the top of every Markdown document in the 2nd Brain.
Metadata helps humans and AI coding assistants understand ownership, document status, review freshness, and topic classification before using the document for planning or implementation.

## Standard Metadata Block

Copy this block into new Markdown files and replace the bracketed values.

```yaml
---
title: [Document Title]
owner: [Product | Architecture | Backend | Frontend | QA | DevOps | Security | Data]
status: [draft | review | approved | deprecated]
last_reviewed: [YYYY-MM-DD]
tags:
  - unified-commerce
  - [module-name]
  - [document-type]
---
```

## Field Rules

| Field | Required | Rule |
|---|---:|---|
| `title` | Yes | Must clearly describe the document. |
| `owner` | Yes | Must identify the team or role responsible for the document. |
| `status` | Yes | Must show whether the document is safe to use for implementation. |
| `last_reviewed` | Yes | Update only when the document content is meaningfully changed or reviewed. |
| `tags` | Yes | Use practical tags that help search and filtering. |

## Status Values

| Status | Meaning | Implementation Use |
|---|---|---|
| `draft` | Work in progress. | Do not implement without review. |
| `review` | Ready for stakeholder or technical review. | Use carefully; unresolved items may remain. |
| `approved` | Accepted as source documentation. | Safe for implementation planning. |
| `deprecated` | No longer current. | Do not use for new implementation. |

## Owner Examples

| Document Type | Suggested Owner |
|---|---|
| Product scope | Product / Architecture |
| Tenancy or security rule | Architecture / Security |
| Schema reference | Data / Backend |
| Backend implementation guide | Backend / Architecture |
| Frontend implementation guide | Frontend / Architecture |
| User flow | Product / UX / Engineering |
| QA checklist | QA / Engineering |

## Tag Examples

Use tags that match the system area.

```yaml
tags:
  - unified-commerce
  - catalog
  - feature-spec
  - multi-tenant
```

```yaml
tags:
  - unified-commerce
  - pos
  - offline-first
  - user-flow
```

```yaml
tags:
  - unified-commerce
  - permissions
  - rbac
  - tenant-configuration
```

## Required Project Tags

Use these tags when relevant:

| Tag | Use When |
|---|---|
| `multi-tenant` | Document affects tenant boundaries. |
| `platform-admin` | Document affects platform-side administration. |
| `tenant-admin` | Document affects tenant-side administration. |
| `rbac` | Document affects roles, permissions, or feature access. |
| `offline-first` | Document affects POS offline behavior or sync. |
| `pos` | Document affects E-POS flows. |
| `ecommerce` | Document affects online storefront or orders. |
| `schema` | Document maps to database entities. |
| `clean-architecture` | Document affects backend layering. |
| `frontend-feature` | Document affects React feature implementation. |

## Metadata Checklist

Before saving a new document, check:

- [ ] Title is specific.
- [ ] Owner is clear.
- [ ] Status is correct.
- [ ] `last_reviewed` uses `YYYY-MM-DD`.
- [ ] Tags are useful and not decorative.
- [ ] Deprecated documents are not linked as active implementation references.
- [ ] AI assistants can understand whether the document is safe to use.

## Common Mistakes to Avoid

Do not use vague titles such as `Notes`, `New File`, or `Feature`.
Do not mark a document `approved` until the content is reviewed.
Do not update `last_reviewed` for simple formatting changes unless the content was also checked.
Do not add unrelated tags to make the document look important.
