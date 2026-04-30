---
title: Database Overview
owner: Architecture / Data
status: active
last_reviewed: 2026-04-30
project: Unified E-POS + E-Commerce
stack: .NET Web API, Clean Architecture, React TypeScript, Tailwind CSS, TanStack Query, Zustand, PostgreSQL, EF Core
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
  - Unified_Commerce_Scope_V1.docx
  - Backend Architecture Document
tags:
  - database
  - overview
  - postgresql
---

# Database Overview

## Purpose

This file explains the database direction for the Unified E-POS + E-Commerce platform.
It is an implementation guide for PostgreSQL + EF Core, not a replacement for the entity reference files.

## Database Responsibility

The database must support one unified commerce platform with:

- Platform and tenant management with document sequences.
- Outlet management with addresses.
- Tenant-bound staff access with OTP verification support.
- Tenant-specific customers with wishlist, reviews, and loyalty membership.
- Shared catalog for POS and E-Commerce with attribute templates and product reviews.
- Variant-level stock, pricing, sale, cart, and order flows.
- POS sales and E-Commerce orders as separate transaction models.
- POS device registration, till assignment, cash drawer, and session reconciliation.
- E-Commerce fulfillment, delivery zones, delivery tracking.
- Unified payments and refunds.
- Explicit returns and exchanges.
- Typed offline sync queues for sale and payment staging.
- Reporting read models for daily operational summaries.
- Audit, tenant settings, feature flags, and UI themes.

## Table Count by Module

| Module | Tables |
|---|---|
| 1. Platform and Tenant Foundation | 5 |
| 2. Identity, RBAC and Feature Access | 9 |
| 3. Tenant Runtime Configuration | 3 |
| 4. Catalog, Tax and Pricing | 22 |
| 5. Inventory and Stock Control | 13 |
| 6. POS Devices, Sessions and Sales | 8 |
| 7. Customer, Cart and E-Commerce Orders | 21 |
| 8. Fulfillment, Pickup and Delivery | 6 |
| 9. Payments, Refunds and Receipts | 8 |
| 10. Discounts, Coupons and Approvals | 7 |
| 11. Returns and Exchanges | 8 |
| 12. Receipts, Audit and Offline Sync | 10 |
| 13. Reporting Read Models | 4 |
| **Total** | **124** |

## High-Level Model

```text
platform_users (separate from tenant users)
     │
     ▼
tenants ── outlets ── outlet_addresses
   │          │
   │          └── tills ── pos_devices ── till_sessions ── sales ── sale_lines
   │                │          │
   │                │          └── cash_movements ── cash_count_denominations
   │                └── inventory_balances ── inventory_channel_allocations
   │                └── stock_movements
   │
   ├── document_sequences (sale/order/return/exchange/receipt/transfer/etc.)
   ├── users ── tenant_user_roles / outlet_user_roles ── roles ── permissions
   ├── otp_verifications ── otp_channels / otp_purposes
   ├── platform_features ── tenant_feature_entitlements ── role_feature_assignments
   │
   ├── customers ── customer_auth_accounts ── customer_auth_identities
   │   └── wishlists ── wishlist_items
   │   └── loyalty_programs ── membership_tiers ── customer_memberships ── loyalty_transactions
   │
   ├── products ── product_variants ── price_list_items
   │   └── attribute_templates ── attribute_template_values
   │   └── attribute_presets ── attribute_preset_items
   │   └── product_reviews
   │
   ├── carts ── cart_items ── orders ── order_items ── order_status_history
   │   └── deliveries ── delivery_items ── delivery_tracking
   │
   ├── payments ── payment_transactions ── sale_payment_allocations / order_payment_allocations
   │   └── refunds
   │
   ├── returns ── return_lines ── return_refund_allocations
   │   └── exchanges ── exchange_lines ── exchange_payment_allocations / exchange_refund_allocations
   │
   ├── offline_sync_batches ── offline_sync_items
   │   └── offline_sale_sync_queue (typed staging extension)
   │   └── offline_payment_sync_queue (typed staging extension)
   │   └── offline_sync_conflicts ── offline_sync_audit_logs
   │
   ├── daily_sales_summaries / daily_payment_summaries
   │   daily_inventory_summaries / daily_discount_return_summaries
   │
   └── feature_flags / ui_themes / tenant_settings / audit_logs / receipt_templates
```

## Main Design Decisions

| Decision | Implementation Meaning |
|---|---|
| Platform users are separate | `platform_users` must not be mixed with tenant staff `users`. |
| Staff users are tenant-bound | `users.tenant_id` is required and cannot represent cross-tenant staff. |
| Customers are tenant-specific | Same customer email/phone can exist under different tenants. |
| Variants are sellable units | POS and E-Commerce transactions reference `variant_id`. |
| Inventory ledger is authoritative | `stock_movements` stores movement history; balances are projections. |
| Returns/exchanges are explicit | Use `returns` and `exchanges`, not negative sale rows. |
| Document sequences are tenant-aware | All business document numbers use `document_sequences`. Use row-level locking when allocating. |
| POS devices are registered | `pos_devices` owns device identity; `tills` are assigned to devices. |
| Typed offline queues are staging | `offline_sale_sync_queue` and `offline_payment_sync_queue` are extensions of `offline_sync_items`. |
| Reporting uses read models | `daily_*_summaries` tables are pre-aggregated; do not re-aggregate from raw transactions for dashboards. |
| Configuration is scoped | Settings, flags, and themes belong to tenants with optional outlet/user/channel scope. |

## Module Entity File References

Read the module-wise entity files under [entities/](entities/) before creating migrations:

- Platform Foundation: [platform-foundation-entities.md](entities/platform-foundation-entities.md)
- Identity and RBAC: [identity-access-entities.md](entities/identity-access-entities.md)
- Catalog: [product-catalog-entities.md](entities/product-catalog-entities.md)
- Inventory: [inventory-entities.md](entities/inventory-entities.md)
- POS Sales: [pos-sales-entities.md](entities/pos-sales-entities.md)
- E-Commerce: [ecommerce-entities.md](entities/ecommerce-entities.md)
- Customer: [customer-entities.md](entities/customer-entities.md)
- OTP Identity: [otp-identity-entities.md](entities/otp-identity-entities.md)
- Loyalty / Membership: [loyalty-membership-entities.md](entities/loyalty-membership-entities.md)
- Fulfillment / Delivery: [fulfillment-delivery-entities.md](entities/fulfillment-delivery-entities.md)
- Payments: [payments-entities.md](entities/payments-entities.md)
- Discounts: [discounts-coupons-entities.md](entities/discounts-coupons-entities.md)
- Returns / Exchanges: [returns-exchanges-entities.md](entities/returns-exchanges-entities.md)
- Tax, Receipts, Audit, Config: [tax-receipt-audit-configuration-entities.md](entities/tax-receipt-audit-configuration-entities.md)
- Reporting Read Models: [reporting-readmodel-entities.md](entities/reporting-readmodel-entities.md)

## Implementation Boundaries

- The schema design document is logical and must be converted into EF Core migrations carefully.
- Same-tenant validation must be enforced in application logic and database constraints where practical.
- Cross-module references must be checked for tenant consistency before writes.
- Business document numbers must be tenant-unique; use `document_sequences` with row-level locking.
- `pos_devices` must be registered before `tills` can be assigned to a terminal.
- `offline_sale_sync_queue` and `offline_payment_sync_queue` are staging tables that extend `offline_sync_items`. They must not become duplicate sources of truth.
- Reporting read models must be populated from real transaction events, not manual totals.

## AI Onboarding Note

CSV/Excel import onboarding is in Phase 1.
AI-assisted extraction from PDF invoices, images, and camera captures is Phase 2.
Do not add AI onboarding persistence tables until Phase 2 scope is formally approved.
