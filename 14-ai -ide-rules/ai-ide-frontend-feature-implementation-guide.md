---
title: "AI IDE Frontend Feature Implementation Guide"
folder: "16-ai-ide/"
document_type: "ai-ide-implementation-guide"
status: "active"
owner: "product-engineering"
last_reviewed: "2026-04-28"
tags: [ai-assistant, frontend, implementation, rules, unified-commerce]
---
# AI IDE Frontend Feature Implementation Guide

## Purpose

Use this guide when a feature documentation folder already exists and the next task is to implement the frontend part of that feature.

This file tells an AI IDE what to read, what to create if missing, where frontend code should go, and which rules must be followed before marking a frontend feature complete.

---

## Scope

Use this guide for:

- New frontend feature implementation
- Existing frontend feature refactoring
- New page creation
- UI workflow changes
- POS cashier screen changes
- Admin, manager, settings, reports, catalog, inventory, sales, and order pages

Do not use this file for backend-only implementation unless the frontend is affected.

---

## Frontend Stack and Authority Rules

| Area | Rule |
|---|---|
| Framework | React |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Server state | TanStack Query |
| Local workflow state | Zustand |
| Offline POS persistence | IndexedDB through `core/offline` |
| Final authorization | Backend API |
| Final validation | Backend API |

Core rule:

```text
Frontend improves usability and speed.
Backend remains the final authority for permission, validation, stock, pricing, and business rules.
```

---

## Files to Read Once Per Frontend Session

Read these once before starting a frontend implementation session.

| File | Why to Read |
|---|---|
| [00-start-here/README.md](../00-start-here/README.md) | Understand the 2nd Brain entry point. |
| [01-product/project-scope.md](../01-product/project-scope.md) | Confirm current project scope. |
| [02-architecture/system-overview.md](../02-architecture/system-overview.md) | Understand the full platform context. |
| [02-architecture/frontend-architecture.md](../02-architecture/frontend-architecture.md) | Understand frontend architecture decisions. |
| [06-frontend/frontend-overview.md](../06-frontend/frontend-overview.md) | Understand frontend boundaries. |
| [06-frontend/frontend-folder-structure.md](../06-frontend/frontend-folder-structure.md) | Understand correct file placement. |
| [06-frontend/frontend-coding-standards.md](../06-frontend/frontend-coding-standards.md) | Follow frontend coding standards. |
| [06-frontend/ui-ux-page-design-rules.md](../06-frontend/ui-ux-page-design-rules.md) | Follow common page UI/UX rules. |

---

## Files to Read for Every Frontend Feature

Read these for every feature before writing or changing frontend code.

| File | Why to Read |
|---|---|
| `07-modules/[module]/features/[feature]/feature-spec.md` | Main feature behaviour, rules, workflow, validation, and permissions. |
| `07-modules/[module]/features/[feature]/feature-history.md` | Existing changes, bug history, and previous decisions. |
| [04-api/api-overview.md](../04-api/api-overview.md) | API boundaries and responsibility. |
| [04-api/request-response-standard.md](../04-api/request-response-standard.md) | Standard request and response shape. |
| [04-api/error-contract.md](../04-api/error-contract.md) | Error handling and UI error mapping. |
| [04-api/tenant-context-api-rules.md](../04-api/tenant-context-api-rules.md) | Tenant, outlet, channel, and user context. |
| [04-api/feature-access-api-rules.md](../04-api/feature-access-api-rules.md) | Feature access and permission rules. |
| [06-frontend/frontend-caching-rules.md](../06-frontend/frontend-caching-rules.md) | Frontend cache responsibility. |
| [06-frontend/api-client-and-query-rules.md](../06-frontend/api-client-and-query-rules.md) | API client and TanStack Query rules. |
| [06-frontend/state-management-rules.md](../06-frontend/state-management-rules.md) | Zustand boundaries. |
| [06-frontend/component-design-rules.md](../06-frontend/component-design-rules.md) | Component structure and reuse rules. |
| [06-frontend/frontend-implementation-checklist.md](../06-frontend/frontend-implementation-checklist.md) | Final frontend checklist. |

---

## Conditional Files to Read

Read only the files that match the feature impact.

| Feature Impact | File |
|---|---|
| Route or guard change | [06-frontend/routing-and-guards.md](../06-frontend/routing-and-guards.md) |
| POS cashier screen | [06-frontend/pos-ui-rules.md](../06-frontend/pos-ui-rules.md) |
| Offline POS behaviour | [06-frontend/offline-frontend-rules.md](../06-frontend/offline-frontend-rules.md) |
| Scanner or printer | [06-frontend/scanner-printer-integration.md](../06-frontend/scanner-printer-integration.md) |
| Theme or tenant UI config | [06-frontend/theme-and-configuration-rules.md](../06-frontend/theme-and-configuration-rules.md) |
| Feature visibility | [06-frontend/feature-access-ui-rules.md](../06-frontend/feature-access-ui-rules.md) |
| New or changed page | [16-ai-ide/frontend-page-ui-ux-gate-rule.md](../16-ai-ide/frontend-page-ui-ux-gate-rule.md) |
| User workflow change | Related file under `08-user-flows/[actor-or-area]/` |

---

## Documentation Gate Before Implementation

Before implementation, confirm that the feature documentation exists.

Required feature folder:

```text
07-modules/[module-name]/features/[feature-name]/
├── feature-spec.md
└── feature-history.md
```

If the feature folder or files are missing:

1. Create the correct module and feature folder path.
2. Copy [12-templates/feature-spec-template.md](../12-templates/feature-spec-template.md) into `feature-spec.md`.
3. Copy [12-templates/feature-history-template.md](../12-templates/feature-history-template.md) into `feature-history.md`.
4. Fill the files using confirmed product, architecture, API, frontend, and UI/UX rules.
5. Do not invent requirements.
6. Put unclear items under `Open Questions`.
7. Start frontend implementation only after both files exist.

---

## User Flow Gate

Create or read a user-flow file when the feature changes a real workflow, screen sequence, cashier action, admin action, manager action, or customer action.

Examples that usually need a user-flow file:

- POS scan-add-pay
- Cart management
- Payment and split payment
- Return or exchange
- Discount request
- Hold or recall sale
- Till open or close
- Offline billing and sync status
- AI onboarding UI
- Tenant, admin, or manager configuration page

If the related user-flow file is missing and the workflow is affected:

1. Create the correct folder under `08-user-flows/[actor-or-area]/`.
2. Create the required user-flow `.md` file.
3. Follow the existing user-flow format and documentation rules.
4. Read related product, architecture, data, API, backend, frontend, and UI/UX files before writing it.
5. Continue frontend implementation only after the workflow is documented.

Do not create a user-flow file for a simple selector, internal hook, theme loader, query helper, or technical component unless the user asks.

---

## Page UI/UX Gate

If the feature adds or changes a frontend page:

1. Read [16-ai-ide/frontend-page-ui-ux-gate-rule.md](../16-ai-ide/frontend-page-ui-ux-gate-rule.md).
2. Read [06-frontend/ui-ux-page-design-rules.md](../06-frontend/ui-ux-page-design-rules.md).
3. Identify the page type before coding.
4. Apply the correct layout, spacing, state, and action hierarchy rules.
5. Refactor the affected page first if the existing UI does not follow the UI/UX guide.

Common page types:

| Page Type | Design Direction |
|---|---|
| POS cashier screen | Fast, touchscreen-first, barcode-first, terminal-like UI. |
| Admin dashboard | Modern SaaS dashboard with clear hierarchy. |
| Manager dashboard | Operational overview with quick decisions and reports. |
| Form page | Clear labels, validation, save/cancel actions. |
| Table or list page | Search, filter, sort, pagination, empty state. |
| Detail page | Summary first, related data grouped, actions visible. |
| Settings page | Safe configuration with clear save, cancel, and reset behaviour. |
| Modal or drawer | Focused task only, no hidden critical actions. |

Every page must include the required loading, empty, error, disabled, permission, and offline states where applicable.

---

## Frontend Implementation Start Rule

```text
Do not implement frontend code until:
- feature-spec.md exists,
- feature-history.md exists,
- related user-flow exists if the feature affects a workflow,
- page UI/UX rules are checked if the feature adds or changes a page,
- related API, frontend, permission, cache, and state rules have been read.
```

---

## Frontend Implementation Flow

1. Confirm the module name and feature name.
2. Read the feature spec.
3. Read the feature history.
4. Create missing feature documentation if required.
5. Read required API rules.
6. Read required frontend query, cache, state, and component rules.
7. Read conditional files based on feature impact.
8. Create or read the user-flow file if workflow is affected.
9. Read UI/UX page rules if a page is added or changed.
10. Identify the correct page type.
11. Place API calls in `features/[feature]/api/`.
12. Use TanStack Query for server state.
13. Use Zustand only for temporary local workflow state.
14. Use `core/offline` for persistent offline POS data.
15. Apply routing, guards, and feature visibility where required.
16. Build or refactor UI using the correct page rules.
17. Keep backend validation and authorization as final authority.
18. Validate POS speed, offline behaviour, and permission behaviour if affected.
19. Update feature history if implementation changes behaviour or fixes a bug.
20. Run the completion checklist before marking the feature complete.

---

## State and Caching Rule

```text
Server state              → TanStack Query
Offline POS data          → IndexedDB / core offline layer
Temporary UI workflow     → Zustand
Feature access display    → Frontend visibility rules
Final permission decision → Backend API
Final business validation → Backend API
```

Rules:

- Do not build a custom global cache system.
- Do not store server-owned data in Zustand.
- Do not use TanStack Query as an offline transaction queue.
- Do not allow cached stock, cached permissions, or cached prices to bypass backend validation.
- Query keys must include tenant, outlet, channel, user, and filter context where required.
- Mutations must invalidate or update the affected queries.

---

## File Placement Rule

Use the existing frontend folder structure before creating new folders.

Typical placement:

```text
src/features/[feature]/api/          → API calls and query functions
src/features/[feature]/hooks/        → Feature hooks
src/features/[feature]/components/   → Feature-specific components
src/features/[feature]/pages/        → Feature page if feature-owned
src/pages/                           → Route-level pages if project uses page shell structure
src/core/api/                        → Shared HTTP client only
src/core/offline/                    → Offline persistence and sync helpers
src/core/config/                     → Shared app configuration
src/app/                             → Providers, layouts, routes, app shell
```

Do not place API calls directly inside page or component files.

---

## Coding Standard Rule

Before writing or changing frontend code, follow:

- [06-frontend/frontend-coding-standards.md](../06-frontend/frontend-coding-standards.md)
- [06-frontend/component-design-rules.md](../06-frontend/component-design-rules.md)
- [06-frontend/api-client-and-query-rules.md](../06-frontend/api-client-and-query-rules.md)
- [06-frontend/state-management-rules.md](../06-frontend/state-management-rules.md)

Implementation rules:

- Use React with TypeScript.
- Use Tailwind CSS consistently.
- Use typed API request and response models.
- Use TanStack Query for server state.
- Use Zustand only for local workflow state.
- Use IndexedDB through `core/offline` for persistent offline POS data.
- Keep feature components small and reusable.
- Keep business validation aligned with backend rules.
- Keep POS pages touchscreen-first, barcode-first, and fast.

---

## Do Not Do

- Do not put API calls directly inside UI components.
- Do not store server state in Zustand.
- Do not use TanStack Query cache as an offline transaction queue.
- Do not trust frontend-only permission checks.
- Do not allow cached stock to bypass backend validation.
- Do not confuse backend PostgreSQL cache with frontend offline cache.
- Do not create website-like POS screens with large decorative cards.
- Do not build admin pages without clear hierarchy.
- Do not use random spacing, colors, or button styles.
- Do not create forms without validation messages.
- Do not create tables without loading, empty, and error states.
- Do not hide frequently used primary actions inside menus.
- Do not add animations that slow down cashier or admin workflows.
- Do not break POS speed with unnecessary UI steps.

---

## Completion Checklist

Use this checklist before marking the frontend feature complete.

### Documentation

- [ ] Feature spec exists and was followed.
- [ ] Feature history exists and was checked.
- [ ] Missing documentation was created only when required.
- [ ] User-flow file exists if the feature affects a workflow.
- [ ] Feature history was updated if behaviour changed or a bug was fixed.

### Architecture and Code

- [ ] Files are placed in the correct frontend folders.
- [ ] API calls are not inside UI components.
- [ ] TanStack Query is used for server state.
- [ ] Zustand is only used for local workflow state.
- [ ] Offline data uses `core/offline` where required.
- [ ] Query keys include tenant, outlet, channel, user, and filter context where needed.
- [ ] Mutations invalidate or update related queries.

### Permission and Validation

- [ ] Feature access UI does not replace backend authorization.
- [ ] Backend remains final authority for validation.
- [ ] Cached stock, price, and permission data cannot bypass backend rules.

### UI/UX

- [ ] Correct page type was identified before implementation.
- [ ] UI/UX page design rules were followed.
- [ ] Page has a clear title, primary action, and layout hierarchy.
- [ ] Loading, empty, error, disabled, permission, and offline states are handled where applicable.
- [ ] Forms show clear validation messages.
- [ ] Tables/lists include required search, filter, sort, pagination, and empty state behaviour.
- [ ] Admin and manager pages follow modern SaaS dashboard style.
- [ ] POS pages follow fast touchscreen-first operational style.
- [ ] Responsive behaviour was checked.
- [ ] Accessibility basics were checked.

---

## Coding Comment Rules

### Purpose

Use comments only when they add real value.

Do not add comments for every line of code. Good code should be readable through clear naming, small functions, and simple structure.

A comment should explain **why** something is done, not repeat **what** the code already says.

---

## Main Rule

```txt
Readable code explains WHAT it does.
A useful comment explains WHY it is done that way. 
```
