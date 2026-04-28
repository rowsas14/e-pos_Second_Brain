---
title: "Feature Flag Dummy Model Feature Specification"
folder: "07-modules/settings-configuration/features/feature-flags/"
template_type: "feature-spec"
status: "active"
owner: "product-engineering"
last_reviewed: "2026-04-28"
tags: [feature-spec, unified-commerce, settings, feature-flags, configuration]
---
# Feature Flag Dummy Model Feature Specification

## 1. Purpose
Define a mechanism to enable or disable specific UI features based on tenant configuration. This allows the platform to support different service tiers (e.g., Basic vs Premium) and control the rollout of new features.

## 2. Related Documents
- [Tenancy Model](../../../../02-architecture/tenancy-model.md)
- [Feature Access UI Rules](../../../../06-frontend/feature-access-ui-rules.md)
- [Routing and Guards](../../../../06-frontend/routing-and-guards.md)
- [Feature History](./feature-history.md)

## 3. Problem Statement
1. Not all tenants need all features (e.g., E-Commerce sync, Advanced Analytics).
2. We need a way to hide incomplete or premium features from certain tenants without changing code.
3. A dummy model is needed for the foundation phase to allow UI development while the backend feature flag system is still in progress.

## 4. Scope
### In Scope
- [x] Predefined dummy feature flags (e.g., `pos.split_payment`, `pos.returns`, `ecommerce.sync`).
- [x] Integration with `session.store.ts` to hold active feature flags.
- [x] Helper hook `useFeatureFlags` for checking flag status in components.
- [x] UI component visibility based on flags.

### Out of Scope
- [ ] Backend feature flag management API.
- [ ] A/B testing or gradual rollout logic.
- [ ] Persistent storage of flag overrides.

## 5. Actors and Permissions
| Actor / Role | Access Needed | Notes |
|---|---|---|
| Platform Admin | Read/Write | Assign available features to a tenant. |
| Tenant Admin | Read/Write | Toggle enabled features within their allowed set. |

## 6. Business Rules
1. **Tenant Isolation**: Feature flags are scoped to the active tenant.
2. **Default State**: Features are disabled by default unless explicitly enabled in the dummy config.
3. **Frontend Only**: This model is for UI visibility only; backend remains the source of truth.

## 12. Frontend Impact
| Frontend Area | Impact |
|---|---|
| `src/core/config/` | `featureFlags.ts` logic and types. |
| `src/state/` | `session.store.ts` updates to hold flag state. |
| `src/mocks/` | `identity.mock.ts` expanded with tenant flags. |
