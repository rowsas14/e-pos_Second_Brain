---
title: "Role + Permission Dummy Model Feature Specification"
folder: "07-modules/identity-access/features/role-permission-dummy-model/"
template_type: "feature-spec"
status: "active"
owner: "product-engineering"
last_reviewed: "2026-04-27"
tags: [feature-spec, unified-commerce, identity-access, rbac, permissions]
---
# Role + Permission Dummy Model Feature Specification

## 1. Purpose
Define a flexible frontend Role-Based Access Control (RBAC) mechanism. This allows the UI to adapt based on user permissions without hard-coding role-specific logic, ensuring the system can support tenant-specific role configurations in the future.

## 2. Related Documents
- [Role Permission Capability Model](../../../../02-architecture/role-permission-capability-model.md)
- [Feature Access UI Rules](../../../../06-frontend/feature-access-ui-rules.md)
- [Routing and Guards](../../../../06-frontend/routing-and-guards.md)
- [Feature History](./feature-history.md)

## 3. Problem Statement
1. Hard-coding checks like `if (user.role === 'cashier')` makes the system rigid and difficult to customize for different tenants.
2. Without a granular permission model, it's hard to control access to specific UI actions (e.g., "approve discount", "void sale").
3. A dummy model is needed for the foundation phase to allow UI development while the backend RBAC is still in progress.

## 4. Scope
### In Scope
- [x] Predefined dummy roles (Platform Admin, Tenant Admin, Manager, Cashier).
- [x] Granular permission catalog (e.g., `pos.complete_sale`, `inventory.adjust_stock`).
- [x] Role-to-permission mapping for dummy roles.
- [x] Integration with `session.store.ts` to hold active permissions.
- [x] Helper functions for permission checks (`hasPermission`, `hasRole`, etc.).
- [x] UI component visibility based on permissions.

### Out of Scope
- [ ] Backend permission enforcement.
- [ ] Role/Permission management UI for Tenant Admins.
- [ ] Persistent storage of permission changes (dummy model only).

## 5. Actors and Permissions
| Actor / Role | Default Access | Notes |
|---|---|---|
| Platform Admin | All System | Manage tenants and global capabilities. |
| Tenant Admin | All Tenant | Manage tenant settings, users, and themes. |
| Manager | POS + Reporting | Manage outlet operations and approve exceptions. |
| Cashier | POS Operations | Process sales and basic till actions. |

Rules:
- Permission keys follow `module.action` format.
- Permission checks should be the primary method for UI visibility.

## 6. Business Rules
1. **No Hard-coded Roles**: UI components must use `hasPermission()` instead of checking `user.role` directly.
2. **Permission Inheritance**: Permissions are additive; a user has all permissions assigned to their role.
3. **Frontend Only**: This model is for UI visibility only; backend remains the source of truth for authorization.
4. **Tenant Configuration Ready**: The mapping layer should be designed to be replaced by a backend response per tenant later.

## 7. User Workflow
1. User logs in.
2. Based on the user's role (from mock), a list of permissions is loaded into the `session.store`.
3. UI components call `hasPermission('pos.void_sale')` to determine button visibility.
4. If permission is missing, the button is hidden or disabled.

## 8. Validation Rules
| Validation | Layer | Failure Behaviour |
|---|---|---|
| Permission key existence | Frontend | Return `false` (default deny). |

## 9. Data Model Impact
| Entity / Table | C | R | U | D | Notes |
|---|---:|---:|---:|---:|---|
| roles | | R | | | Load dummy roles. |
| permissions | | R | | | Load dummy permission list. |

## 10. API Impact
N/A (Frontend dummy foundation).

## 11. Backend Impact
N/A.

## 12. Frontend Impact
| Frontend Area | Impact |
|---|---|
| `src/core/auth/` | `hasPermission` helper functions. |
| `src/state/` | `session.store.ts` permission array. |
| `src/mocks/` | `identity.mock.ts` expanded with roles/permissions. |

## 13. Offline / Sync Impact
Permissions must be cached as part of the session for offline POS usage.

## 14. Audit and Reporting Impact
N/A.

## 15. Acceptance Checklist
- [x] Dummy roles and permissions created.
- [x] `hasPermission` helper works correctly.
- [x] POS UI uses permissions for action visibility.
- [x] No role-name string checks in components.

## 16. Open Questions
- Should we support user-specific permission overrides? (Initial: Role-based only).
