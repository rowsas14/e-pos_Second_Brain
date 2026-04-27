---
title: "Customer Entities"
owner: "Architecture / Data"
status: "draft"
last_reviewed: "2026-04-25"
project: "Unified E-POS + E-Commerce"
stack: ".NET Web API, Clean Architecture, React TypeScript, Tailwind CSS, TanStack Query, Zustand, PostgreSQL, EF Core"
source_documents:
  - "Updated BRD / Scope Document"
  - "Schema Design Document"
  - "Backend Architecture Document"
  - "Frontend Architecture Document"
tags:
  - "entities"
  - "schema"
  - "data"
---

# Customer Entities

## Purpose

Documents tenant-specific customers, customer authentication, memberships, addresses, and OTP verification records.

## Entities

### `customers`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** email, normalized_email, phone, normalized_phone, full_name, first_name, last_name, status, source, created_at
- **Key constraints/rules:** Unique email/phone per tenant where not null; same email may exist under different tenants.

### `customer_auth_accounts`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, customer_id
- **Important columns:** status, last_login_at, created_at
- **Key constraints/rules:** Unique `(tenant_id, customer_id)`; tenant must match customer.

### `customer_auth_identities`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, account_id
- **Important columns:** provider, provider_subject, username, password_hash, verification flags, created_at
- **Key constraints/rules:** Unique `(tenant_id, provider, provider_subject)` where subject exists; unique `(account_id, provider)`.

### `membership_tiers`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id
- **Important columns:** code, name, points_multiplier, status
- **Key constraints/rules:** Unique `(tenant_id, code)`.

### `customer_memberships`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, customer_id, tier_id
- **Important columns:** membership_no, points_balance, join_date, expiry_date, status
- **Key constraints/rules:** Unique `(tenant_id, membership_no)` and `(tenant_id, customer_id)`; tenants must match.

### `customer_addresses`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, customer_id
- **Important columns:** address_type, address fields, is_default, created_at
- **Key constraints/rules:** Address type billing/shipping/other.

### `otp_channels`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference codes email/sms/whatsapp.

### `otp_purposes`

- **Primary key:** `id` smallint
- **Foreign keys:** None
- **Important columns:** code, name
- **Key constraints/rules:** Reference codes login/signup/reset_password/verify_phone/verify_email.

### `customer_otp_verifications`

- **Primary key:** `id` uuid
- **Foreign keys:** tenant_id, account_id, otp_channel_id, otp_purpose_id
- **Important columns:** destination, otp_code_hash, expires_at, verified_at, attempt_count, status, created_at
- **Key constraints/rules:** Status pending/verified/expired/blocked.

## Module rules

- Customers are tenant-specific; do not create global customer identity.
- Membership is tenant-specific and not shared globally.
- Bulk import must detect duplicates by mobile number according to the BRD.

## Related files

- [ecommerce-entities.md](ecommerce-entities.md)
- [pos-sales-entities.md](pos-sales-entities.md)
- [payments-entities.md](payments-entities.md)
