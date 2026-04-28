# Frontend Page UI/UX Gate Rule

## Purpose

Use this file before creating, changing, or refactoring any frontend page.

This is a gate rule for AI IDEs and developers. It prevents weak, inconsistent, website-like, or unusable UI from entering the E-POS / E-Commerce frontend.

The goal is simple:

```text
Every page must be modern, readable, consistent, fast, and usable by non-technical users.
```

---

## When to Use This File

Use this file when the task includes any of the following:

- Creating a new frontend page
- Changing an existing frontend page
- Refactoring a UI screen
- Adding a form, table, list, detail page, modal, drawer, or dashboard
- Changing POS cashier UI
- Changing admin, manager, settings, catalog, inventory, sales, order, or report pages
- Fixing UI/UX issues found during implementation

Do not skip this file just because the feature is small.

---

## Required Files to Read First

Before designing or coding the page, read these files:

| File | Why |
|---|---|
| [frontend-implement.md](./frontend-implement.md) | Understand frontend implementation rules. |
| [ui-ux-page-design-rules.md](../06-frontend/ui-ux-page-design-rules.md) | Understand common UI/UX rules. |
| [frontend-folder-structure.md](../06-frontend/frontend-folder-structure.md) | Place files correctly. |
| [component-design-rules.md](../06-frontend/component-design-rules.md) | Build reusable components correctly. |
| [api-client-and-query-rules.md](../06-frontend/api-client-and-query-rules.md) | Handle API and TanStack Query correctly. |
| [feature-access-ui-rules.md](../06-frontend/feature-access-ui-rules.md) | Apply feature visibility correctly. |

Also read conditional files when relevant:

| Condition | File |
|---|---|
| POS cashier page | [pos-ui-rules.md](../06-frontend/pos-ui-rules.md) |
| Offline POS behaviour | [offline-frontend-rules.md](../06-frontend/offline-frontend-rules.md) |
| Route or guard change | [routing-and-guards.md](../06-frontend/routing-and-guards.md) |
| Theme or tenant branding | [theme-and-configuration-rules.md](../06-frontend/theme-and-configuration-rules.md) |
| Scanner or printer UI | [scanner-printer-integration.md](../06-frontend/scanner-printer-integration.md) |

---

## Page Type Must Be Identified First

Before coding, identify the page type.

| Page Type | Main UI Direction |
|---|---|
| POS cashier screen | Fast, touchscreen-first, barcode-first, terminal-like UI. |
| Admin dashboard | Modern SaaS dashboard with clear hierarchy and safe controls. |
| Manager dashboard | Operational summary, quick decisions, charts, and alerts. |
| Form page | Clear labels, validation, save/cancel behaviour. |
| Table or list page | Search, filters, sorting, pagination, bulk actions, empty state. |
| Detail page | Summary first, related records grouped, actions visible. |
| Settings page | Safe configuration with clear save, cancel, reset, and warning states. |
| Modal or drawer | Focused task only, no full-page complexity inside modal. |
| Report page | Filters first, summary cards, table/chart, export actions. |

If the page type is unclear, choose the closest type and document the assumption in the implementation notes.

---

## Page Contract

Every frontend page must have:

- Clear page title
- Short helper description when needed
- One clear primary action
- Secondary actions only where useful
- Consistent spacing
- Consistent button hierarchy
- Loading state
- Empty state
- Error state
- Disabled state where actions are not allowed
- Permission or feature-disabled state where required
- Offline state where required
- Responsive layout
- Accessible labels and keyboard-friendly controls

A page is not complete if any required state is missing.

---

## Layout Gate

Before implementation, check the page layout.

The page must answer these questions visually:

1. Where am I?
2. What is the main task?
3. What is the most important action?
4. What data needs attention first?
5. What can I safely ignore?
6. What happens if there is no data?
7. What happens if the API fails?
8. What happens if I do not have permission?

If the layout does not answer these questions, redesign it before coding.

---

## POS Page Gate

POS pages are not normal website pages.

POS cashier pages must follow these rules:

- Search or scan input must be highly visible.
- Barcode-first flow must be supported.
- Basket/cart must stay visible where applicable.
- Total amount must be always visible during checkout.
- Primary payment action must be obvious.
- Touch targets must be large enough for fast cashier use.
- Avoid unnecessary popups during fast billing.
- Avoid decorative cards, large images, and marketing-style spacing.
- Show offline/sync status clearly when offline mode is involved.
- Do not add extra steps that slow scan-add-pay workflow.

Use POS design only for operational cashier screens, not for admin dashboard pages.

---

## Admin and Manager Page Gate

Admin and manager pages should feel like a modern SaaS product.

Rules:

- Use clear page header, action area, and content area.
- Show key metrics before detailed tables when useful.
- Keep destructive actions away from primary actions.
- Use filters and search for large data sets.
- Use confirmation for risky actions.
- Use clear labels instead of icon-only actions.
- Keep page density balanced: not too empty, not crowded.
- Use charts only when they help decision-making.

Do not make admin pages look like POS terminal screens.

---

## Form Page Gate

Every form page must include:

- Clear field labels
- Required field indication
- Inline validation messages
- Server error mapping
- Save and cancel actions
- Disabled submit while saving
- Success feedback after save
- Unsaved-change warning where required

Rules:

- Do not hide important fields inside unclear tabs.
- Do not use placeholder text as the only label.
- Do not allow duplicate submit clicks.
- Do not show raw backend error messages to users.

---

## Table and List Page Gate

Every table or list page must include the relevant controls:

- Search
- Filter
- Sort
- Pagination or infinite loading
- Row action rules
- Empty state
- Loading skeleton or loading indicator
- Error state with retry
- Permission-aware actions

Rules:

- Do not show a blank table without explanation.
- Do not overload each row with too many buttons.
- Use bulk actions only when the workflow needs them.
- Keep frequently used actions visible.
- Put dangerous actions behind confirmation.

---

## Detail Page Gate

Detail pages must show the most important information first.

Recommended order:

1. Title and status
2. Summary card
3. Primary actions
4. Key details
5. Related records
6. History or audit trail where relevant

Rules:

- Do not bury status or primary action deep in the page.
- Do not mix unrelated sections without grouping.
- Do not show editable fields unless the user is in edit mode.

---

## Modal and Drawer Gate

Use modals and drawers only for focused tasks.

Good use cases:

- Confirm action
- Quick edit
- Add small record
- View short detail
- Apply filter

Bad use cases:

- Complex multi-step workflow
- Full feature implementation
- Large form with many sections
- POS payment flow if it slows cashier work

Rules:

- Modal title must clearly describe the action.
- Primary and cancel actions must be visible.
- Close behaviour must be safe.
- Destructive actions must be clearly marked.

---

## State Gate

Every page must handle user-facing states.

| State | Required Behaviour |
|---|---|
| Loading | Show skeleton, spinner, or clear loading text. |
| Empty | Explain why no data is shown and what to do next. |
| Error | Show readable error and retry option where possible. |
| Disabled | Explain why action is disabled when not obvious. |
| Permission denied | Hide or disable action based on feature access rules. |
| Offline | Show offline limitation and sync state where relevant. |
| Success | Confirm completed action without blocking workflow. |

Do not leave users guessing.

---

## Button Hierarchy Gate

Use button hierarchy consistently.

| Button Type | Usage |
|---|---|
| Primary | Main action on the page. Usually only one primary action per section. |
| Secondary | Useful but less important action. |
| Tertiary / ghost | Low-priority action. |
| Destructive | Delete, cancel transaction, void sale, remove critical data. |
| Disabled | Action unavailable due to state, permission, or missing input. |

Rules:

- Do not show multiple competing primary buttons.
- Do not hide the main action inside a menu.
- Do not make destructive actions visually similar to safe actions.

---

## Spacing and Typography Gate

Use consistent spacing and readable typography.

Rules:

- Page sections must have clear separation.
- Related controls must be grouped together.
- Labels must be readable.
- Numbers, prices, totals, and statuses must be easy to scan.
- POS totals and payment amounts must be visually strong.
- Avoid tiny text for operational values.

Do not randomly choose spacing, font sizes, or card styles per page.

---

## Responsive Gate

Every page must work on expected screen sizes.

Minimum checks:

- Desktop admin layout
- Laptop layout
- Tablet layout if used by managers or POS operators
- POS terminal resolution if cashier screen

Rules:

- Do not let tables overflow without handling.
- Do not hide critical actions on smaller screens.
- Do not make POS controls too small on touch screens.

---

## Accessibility Gate

Minimum accessibility rules:

- Inputs have labels.
- Buttons have readable text or accessible labels.
- Color is not the only way to show status.
- Focus state is visible.
- Keyboard navigation works for common forms and dialogs.
- Error messages are close to the field or action they affect.

Accessibility is not optional for admin and POS workflows.

---

## Do Not Do

- Do not create website-like POS pages.
- Do not create admin pages without clear hierarchy.
- Do not use random colors, spacing, or button styles.
- Do not create forms without validation messages.
- Do not create tables without loading, empty, and error states.
- Do not place API calls directly inside UI components.
- Do not use frontend-only permission checks as final security.
- Do not use animations that slow down operational workflows.
- Do not hide frequent actions inside menus.
- Do not add UI that is not supported by the feature spec.

---

## AI IDE Output Rule

When implementing a page, the AI IDE must briefly state:

- Page type selected
- Files read before implementation
- Main layout decision
- State handling added
- Permission/feature visibility handling added
- Offline handling added if relevant
- Any assumptions or open questions

Do not generate code silently without confirming the page rules were applied.

---

## Final Gate Checklist

Before marking the page complete, confirm:

- [ ] Correct page type was identified.
- [ ] Feature spec was followed.
- [ ] UI/UX page design rules were followed.
- [ ] Page title and primary action are clear.
- [ ] Layout hierarchy is readable.
- [ ] Loading state is implemented.
- [ ] Empty state is implemented.
- [ ] Error state is implemented.
- [ ] Disabled state is handled.
- [ ] Permission or feature-disabled state is handled.
- [ ] Offline state is handled where required.
- [ ] Forms have labels and validation messages.
- [ ] Tables/lists have search, filter, sort, or pagination where required.
- [ ] POS screens remain fast and touch-friendly where applicable.
- [ ] Admin and manager screens follow modern SaaS style.
- [ ] Responsive behaviour was checked.
- [ ] Accessibility basics were checked.
- [ ] No unrelated UI was added.

If any checklist item fails, refactor the page before completing the feature.
