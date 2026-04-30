---
title: Identity and Access Entities
owner: Architecture / Data
status: active
last_reviewed: 2026-04-30
tags:
  - database
  - entities
  - identity
  - rbac
  - roles
  - permissions
  - feature-access
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
---

# Identity and Access Entities

## Module
2. Identity, RBAC and Feature Access

## Tables
`users`, `roles`, `permissions`, `role_permissions`, `tenant_user_roles`, `outlet_user_roles`, `platform_features`, `tenant_feature_entitlements`, `role_feature_assignments`

---

## users

**Purpose:** Tenant-bound staff user accounts.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. Staff are tenant-bound. |
| email | citext | NOT NULL | Login email (unique inside tenant). |
| password_hash | varchar(255) | NOT NULL | Hashed password only. |
| full_name | varchar(200) | NOT NULL | Display name. |
| phone | varchar(40) | NULL | Optional phone. |
| status | varchar(30) | NOT NULL CHECK | `active`, `inactive`, `suspended`. |
| last_login_at | timestamptz | NULL | Last successful login. |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, email).
- Staff users are strictly tenant-bound. Cannot be shared across tenants.
- Platform admins use `platform_users`, not `users`.

---

## roles

**Purpose:** Tenant-owned role definitions.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| code | varchar(60) | NOT NULL | Role code inside tenant. |
| name | varchar(200) | NOT NULL | Display name. |
| scope | varchar(30) | NOT NULL CHECK | `tenant`, `outlet`. |
| is_system | boolean | NOT NULL DEFAULT false | True = default system role (read-only). |
| created_at | timestamptz | NOT NULL | Creation time. |
| updated_at | timestamptz | NOT NULL | Last update time. |

**Rules:**
- UNIQUE (tenant_id, code).
- System roles can be used as defaults, but tenants can define custom roles.
- Role scope determines whether assignment is at tenant or outlet level.

---

## permissions

**Purpose:** System-defined permission catalog by module and action.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| module | varchar(60) | NOT NULL | Module this permission belongs to (e.g., `pos`, `catalog`, `inventory`). |
| code | varchar(100) | NOT NULL UNIQUE | Permission code (e.g., `pos.complete_sale`, `discount.approve`). |
| label | varchar(200) | NOT NULL | Human-readable description. |
| is_sensitive | boolean | NOT NULL DEFAULT false | True = requires audit logging when exercised. |
| created_at | timestamptz | NOT NULL | Creation time. |

**Rules:**
- Permission codes are system-defined and should not be invented ad-hoc.
- Sensitive permissions trigger audit log on exercise.
- Backend must validate permission on every request, not just frontend.

### Default Permission Matrix

| Role | Key Permissions |
|---|---|
| Platform Admin | All platform-level actions via `platform_users`. Not a tenant `role`. |
| Tenant Admin | Full tenant configuration, catalog, pricing, user management, reports, settings. |
| Store Manager | Approve discounts, void/cancel sales, approve cash movements, view reports, manage stock events. |
| Cashier | Open till, complete sale, hold/recall sale, accept payment, print receipt, process return (configured). |
| Inventory Staff | View and adjust stock, transfer stock, post stocktakes, import products (configured). |
| E-Commerce Staff | Manage product listings, process online orders, manage fulfillment, view reports. |
| Customer | View own orders, manage own cart, wishlist, reviews, loyalty points (not a staff role). |

---

## role_permissions

**Purpose:** Links permissions to roles.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| role_id | uuid | NOT NULL FK | References `roles(id)`. |
| permission_id | uuid | NOT NULL FK | References `permissions(id)`. |
| created_at | timestamptz | NOT NULL | Creation time. |

**Rules:**
- UNIQUE (tenant_id, role_id, permission_id).
- Default role-permission sets can be seeded, but tenant must be able to modify.

---

## tenant_user_roles

**Purpose:** Tenant-level role assignment for a staff user.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| user_id | uuid | NOT NULL FK | References `users(id)`. |
| role_id | uuid | NOT NULL FK | References `roles(id)` (scope = `tenant`). |
| assigned_at | timestamptz | NOT NULL | Assignment timestamp. |
| assigned_by_id | uuid | NULL FK | References `users(id)`. |

**Rules:**
- UNIQUE (tenant_id, user_id, role_id).
- Role scope must be `tenant`.

---

## outlet_user_roles

**Purpose:** Outlet-level staff role assignment.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| outlet_id | uuid | NOT NULL FK | References `outlets(id)`. |
| user_id | uuid | NOT NULL FK | References `users(id)`. |
| role_id | uuid | NOT NULL FK | References `roles(id)` (scope = `outlet`). |
| assigned_at | timestamptz | NOT NULL | Assignment timestamp. |
| assigned_by_id | uuid | NULL FK | References `users(id)`. |

**Rules:**
- UNIQUE (tenant_id, outlet_id, user_id, role_id).
- Role scope must be `outlet`.

---

## platform_features

**Purpose:** System-defined feature capability catalog.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| code | varchar(100) | NOT NULL UNIQUE | Feature code (e.g., `split_payment`, `ai_onboarding`, `loyalty`). |
| name | varchar(200) | NOT NULL | Display name. |
| description | text | NULL | Feature description. |
| is_active | boolean | NOT NULL DEFAULT true | Whether this feature is available in the platform. |
| created_at | timestamptz | NOT NULL | Creation time. |

**Rules:**
- Platform feature codes are system-defined.
- Platform Admin assigns these to tenants via `tenant_feature_entitlements`.

---

## tenant_feature_entitlements

**Purpose:** Records which platform features a tenant has been granted.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| platform_feature_id | uuid | NOT NULL FK | References `platform_features(id)`. |
| is_enabled | boolean | NOT NULL DEFAULT true | Whether the feature is currently enabled for this tenant. |
| granted_at | timestamptz | NOT NULL | When Platform Admin granted this feature. |
| expires_at | timestamptz | NULL | Optional expiry. |
| granted_by_id | uuid | NOT NULL FK | References `platform_users(id)`. |

**Rules:**
- UNIQUE (tenant_id, platform_feature_id).
- Tenant cannot enable a feature not present in `tenant_feature_entitlements`.
- Must be checked before `feature_flags` configuration is meaningful.

---

## role_feature_assignments

**Purpose:** Links platform features to specific tenant roles, controlling which roles can access a feature.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| role_id | uuid | NOT NULL FK | References `roles(id)`. |
| platform_feature_id | uuid | NOT NULL FK | References `platform_features(id)`. |
| created_at | timestamptz | NOT NULL | Creation time. |

**Rules:**
- UNIQUE (tenant_id, role_id, platform_feature_id).
- Feature must be entitled to tenant before role assignment is meaningful.
- Enables granular role-to-feature access control beyond simple permission codes.

## Related Files

- [platform-foundation-entities.md](platform-foundation-entities.md)
- [otp-identity-entities.md](otp-identity-entities.md)
- [../../02-architecture/role-permission-capability-model.md](../../02-architecture/role-permission-capability-model.md)
- [../../07-modules/identity-access/](../../07-modules/identity-access/)
