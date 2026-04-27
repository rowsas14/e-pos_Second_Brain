---
title: "[Feature Name] Feature History"
folder: "07-modules/[module-name]/features/[feature-name]/"
template_type: "feature-history"
status: "template"
owner: "product-engineering"
last_reviewed: "YYYY-MM-DD"
tags:
  - feature-history
  - bugs
  - bug-fixes
  - changelog
  - unified-commerce
---

# [Feature Name] Feature History

## Purpose

This file records only feature-level bugs, bug fixes, and change log entries for **[Feature Name]**.

Use this file to help developers, QA, product people, and AI IDE assistants understand what changed in this feature over time without reading unrelated project history.

Do not use this file for full implementation documentation, release notes, QA test cases, or project-wide changelogs.

---

## Related Documents

Read these files before changing or debugging this feature.

| Document | Link | Purpose |
|---|---|---|
| Feature specification | [feature-spec.md](./feature-spec.md) | Defines the approved feature purpose, scope, rules, workflow, data impact, API impact, and offline impact. |
| Module overview | [../README.md](../README.md) | Explains where this feature fits inside the module. |
| Backend documentation | [../../../05-backend/backend-overview.md](../../../05-backend/backend-overview.md) | Explains backend layer boundaries, services, repositories, DTOs, validation, and exception rules. |
| Frontend documentation | [../../../06-frontend/frontend-overview.md](../../../06-frontend/frontend-overview.md) | Explains frontend structure, state, API usage, POS UI, and feature access UI rules. |
| Bug report template | [../../../12-templates/bug-report-template.md](../../../12-templates/bug-report-template.md) | Use only if a separate bug report file exists or is required. |

---

## Bug History

Record every confirmed bug found in this feature.

| Date | Bug ID | Summary | Severity | Status | Fixed In | Notes |
|---|---|---|---|---|---|---|
| YYYY-MM-DD | BUG-0001 |  | Low / Medium / High / Critical | Open / In Progress / Fixed / Reopened / Closed |  |  |

Severity guidance:

| Severity | Meaning |
|---|---|
| Low | Minor UI or wording issue that does not block the workflow. |
| Medium | Workflow problem with a workaround. |
| High | Blocks an important POS, E-Commerce, payment, inventory, return, exchange, or configuration flow. |
| Critical | Causes data loss, tenant leakage, incorrect payment, incorrect stock, security risk, or failed offline sync. |

---

## Bug Fix Log

Record fixes applied to bugs listed above.

| Date | Bug ID | Root Cause | Fix Summary | Files Changed | Verified By |
|---|---|---|---|---|---|
| YYYY-MM-DD | BUG-0001 |  |  |  |  |

Rules:

- Keep the fix summary short and factual.
- Mention only important files or folders changed.
- Do not paste implementation code here.
- Update the related `feature-spec.md` only if the approved behaviour changed.

---

## Change Log

Record feature-level changes that are not just bug fixes.

| Date | Change Type | Summary | Reason | Impact |
|---|---|---|---|---|
| YYYY-MM-DD | Added / Changed / Removed / Deprecated |  |  |  |

Change type guidance:

| Change Type | Use When |
|---|---|
| Added | A new approved behaviour or field was added to this feature. |
| Changed | Existing approved behaviour changed. |
| Removed | Approved behaviour was removed from scope. |
| Deprecated | Behaviour is still present but should no longer be used for new work. |

---

## Notes

Use this section only for important future notes related to this feature history.

Examples:

- A known bug is accepted temporarily because the feature is not active for all tenants.
- A fix depends on backend, frontend, schema, or API changes in another module.
- A repeated issue should be checked before future implementation work.

Notes:

- 
