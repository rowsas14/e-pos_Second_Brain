---
title: Theme and Configuration Rules
owner: Frontend Team
status: draft
last_reviewed: 2026-04-26
tags:
  - frontend
  - theme
  - tenant-configuration
  - feature-flags
---

# Theme and Configuration Rules

## Purpose

This file defines how tenant-specific themes, settings, feature flags, and UI configuration should affect frontend behavior.
It aligns with schema tables such as `ui_themes`, `tenant_settings`, and `feature_flags`.

## Read before this

- [../03-data/entities/tax-receipt-audit-configuration-entities.md](../03-data/entities/tax-receipt-audit-configuration-entities.md)
- [../02-architecture/role-permission-capability-model.md](../02-architecture/role-permission-capability-model.md)
- [frontend-overview.md](frontend-overview.md)

## Read after this

- [feature-access-ui-rules.md](feature-access-ui-rules.md)
- [component-design-rules.md](component-design-rules.md)

## Source folders

Theme and config are handled through:

```text
bootstrap/providers/ThemeProvider.tsx
features/config/
core/config/env.ts
state/session.store.ts
```

## Theme source

The schema defines tenant-owned `ui_themes` with `theme_tokens` and `is_default`.
The frontend should treat theme as tenant configuration returned by backend, not as hard-coded customer-specific code.

## ThemeProvider responsibility

`ThemeProvider.tsx` should:

- load or receive tenant theme tokens;
- apply supported color, spacing, and typography tokens;
- fallback safely when no custom theme is available;
- avoid breaking POS contrast or tap usability;
- update UI when tenant theme changes after refresh or config reload.

## Tenant settings source

The schema defines `tenant_settings` with scope:

- tenant;
- outlet;
- channel.

Frontend must respect settings only in the correct scope.

Examples:

| Setting scope | Frontend effect |
|---|---|
| tenant | default branding or global workflow toggle. |
| outlet | outlet-specific POS/till behavior. |
| channel | POS vs E-Commerce behavior differences. |

## Feature flags source

The schema defines `feature_flags` with scope:

- tenant;
- outlet;
- user.

Use feature flags to control visibility and availability of subscribed or enabled capabilities.

Examples:

- AI onboarding;
- split payment;
- advanced reporting;
- stock transfer;
- E-Commerce advanced sync;
- settings and invoice design.

## Configuration loading flow

```text
User login/session restore
  ↓
Tenant context known
  ↓
Load access summary + feature flags + theme/settings
  ↓
Apply ThemeProvider and route/menu visibility
  ↓
Feature/page/component checks use config snapshot
```

## POS theme safety rules

Tenant theming must not make POS unusable.

Do not allow theme tokens to break:

- readable cart total;
- visible payment action;
- offline warning visibility;
- error/warning contrast;
- disabled button clarity;
- barcode/search input focus visibility.

## Configuration and access difference

Do not confuse configuration with authorization.

| Concept | Meaning |
|---|---|
| Role permission | whether a user can perform an action. |
| Feature flag | whether a capability is enabled for tenant/outlet/user. |
| Tenant setting | how an enabled feature behaves. |
| Theme token | how UI appears. |

All four may affect the frontend, but backend must still enforce sensitive actions.

## UI behavior examples

| Feature/config | Frontend behavior |
|---|---|
| Split payment disabled | hide or disable split payment option. |
| Return feature disabled | hide return route/action. |
| Offline POS enabled | show offline queue/status controls. |
| E-Commerce-only tenant | POS routes should not appear. |
| POS-only tenant | E-Commerce admin/sync screens should not appear unless enabled. |
| Custom theme | apply tenant tokens while preserving POS usability. |

## Do not

- Do not hard-code one tenant's theme into the codebase.
- Do not expose disabled features through direct routes.
- Do not assume default roles are fixed forever.
- Do not treat frontend config as final authorization.
- Do not apply unsafe theme contrast to POS critical actions.

## Implementation checklist

- [ ] ThemeProvider loads tenant theme safely.
- [ ] Tenant settings are scoped correctly.
- [ ] Feature flags are checked before showing configurable features.
- [ ] Role permission and feature flag are both considered.
- [ ] Backend authorization still exists.
- [ ] POS usability is preserved under custom theme.
- [ ] Missing config has a safe default behavior.

## Related files

- [feature-access-ui-rules.md](feature-access-ui-rules.md)
- [../04-api/feature-access-api-rules.md](../04-api/feature-access-api-rules.md)
- [../05-backend/feature-access-handling.md](../05-backend/feature-access-handling.md)
