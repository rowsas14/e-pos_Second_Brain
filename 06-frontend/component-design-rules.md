---
title: Component Design Rules
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - components
  - react
  - pos-ui
---

# Component Design Rules

## Purpose

This file defines component design rules for React UI work.
It keeps components readable, reusable where useful, and suitable for POS, admin, E-Commerce, and operational workflows.

## Read before this

- [react-architecture-rules.md](react-architecture-rules.md)
- [pos-ui-rules.md](pos-ui-rules.md)

## Read after this

- [frontend-naming-conventions.md](frontend-naming-conventions.md)
- [frontend-implementation-checklist.md](frontend-implementation-checklist.md)

## Component responsibility rule

A component should render UI and handle simple UI events.
It should not own backend API contracts, final business validation, stock authority, payment authority, or tenant authorization.

## Component placement

| Component type | Location |
|---|---|
| POS region component | `shells/<ShellName>/` |
| Feature-only component | `features/<feature>/components/` |
| Page-level composition | `pages/<PageName>.tsx` |
| Provider component | `bootstrap/providers/` |
| Guard component | `bootstrap/router/guards/` |

## Feature components

Feature components should stay close to the feature they support.

Examples:

```text
features/products/components/ProductForm.tsx
features/payments/components/SplitPaymentPanel.tsx
features/returns/components/ReturnLineSelector.tsx
features/inventory/components/StocktakeLineTable.tsx
```

## POS shell components

POS shell components should represent stable screen regions.
They should be optimized for repeat cashier use and clear state display.

Examples:

| Shell | Component responsibility |
|---|---|
| `CartShell` | render current cart, totals, quantity actions. |
| `PaymentShell` | render payment options and payment state. |
| `ProductGridShell` | render search results and quick-add products. |
| `NotificationShell` | render offline/sync/error/action feedback. |

## Props rules

Use explicit prop types.

Good:

```ts
type CartLineProps = {
  variantId: string;
  name: string;
  quantity: number;
  lineTotal: number;
  onIncrease: () => void;
  onDecrease: () => void;
};
```

Avoid:

```ts
type Props = any;
```

## Event handling rule

Components should call passed handlers or feature hooks.
They should not directly construct complex API mutation payloads unless they are a simple form submit component designed for that feature.

## Styling rules

Use Tailwind CSS consistently.

POS styling must prioritize:

- clear action hierarchy;
- readable totals;
- large tap targets;
- visible disabled states;
- high-contrast warnings;
- low visual clutter.

## Shared component caution

Do not make everything shared too early.
Only move a component to a shared location when it is used by multiple features without pulling feature-specific behavior.

Feature-specific examples should stay feature-specific:

- return line selector;
- split payment panel;
- stocktake row editor;
- AI onboarding review row.

## Data fetching rule

Components should not call raw HTTP functions.
Use TanStack Query hooks or feature service hooks.

## Access-aware components

A component can receive `disabled`, `hidden`, or `reason` props from access logic.
It should not hard-code role names.

Example:

```tsx
<ReturnButton disabled={!canProcessReturn} reason={returnAccessReason} />
```

## Loading and empty states

Every operational component that depends on server state should handle:

- loading;
- empty result;
- access denied;
- feature disabled;
- offline unavailable;
- validation error;
- retry where safe.

## Do not

- Do not put API route strings inside components.
- Do not put barcode listener setup inside visual product tiles.
- Do not put printer code inside receipt buttons.
- Do not hard-code tenant-specific theme or role behavior.
- Do not create large components that mix page, API, store, and validation logic.

## Component checklist

- [ ] Component has one clear responsibility.
- [ ] Props are typed.
- [ ] API calls are not inline.
- [ ] Server state uses query hooks.
- [ ] UI/workflow state uses store/hook correctly.
- [ ] Access state is passed or read from approved hook.
- [ ] POS component supports touch usage.
- [ ] Error/loading/empty states are handled.

## Related files

- [react-architecture-rules.md](react-architecture-rules.md)
- [frontend-naming-conventions.md](frontend-naming-conventions.md)
- [pos-ui-rules.md](pos-ui-rules.md)
