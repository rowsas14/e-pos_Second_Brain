---
title: Scan Add Pay User Flow
owner: Product / UX / Engineering
status: draft
last_reviewed: 2026-04-26
tags:
  - unified-commerce
  - cashier
  - user-flow
  - pos
  - sales
  - barcode
  - payment
---

# Scan Add Pay User Flow

## Purpose

This flow documents the core cashier path: scan/search a product, add the sellable variant to cart, collect payment, update inventory, and generate the receipt. It is the primary fast POS flow and must stay barcode-first, touchscreen-first, and low-typing.

## Related Documents

Read before editing this flow:

- Start guide: `../../00-start-here/README.md`
- Product scope: `../../01-product/project-scope.md`
- Architecture overview: `../../02-architecture/system-overview.md`
- Tenancy model: `../../02-architecture/tenancy-model.md`
- API rules: `../../04-api/api-overview.md`
- Backend rules: `../../05-backend/backend-overview.md`
- Frontend rules: `../../06-frontend/frontend-overview.md`
- User-flow template: `../../12-templates/user-flow-template.md`

Read next when implementing:

- POS UI rules: `../../06-frontend/pos-ui-rules.md`
- Feature access API rules: `../../04-api/feature-access-api-rules.md`
- Tenant context API rules: `../../04-api/tenant-context-api-rules.md`
- Data model: `../../03-data/database-overview.md`


## Flow Summary

| Field | Value |
|---|---|
| Flow name | Scan, add, pay |
| Module | POS Sales |
| Primary actor | Cashier |
| Channel | POS |
| Trigger | Customer brings items to checkout |
| Result | Completed sale with payment, stock movement, and receipt |
| Offline support | Yes for cached products and offline-safe payment modes |

## Preconditions

- Cashier has an open till session.
- POS feature is enabled for the tenant/outlet.
- Product catalogue and pricing are available online or cached locally.
- Sellable item has an active `product_variants` row.
- Payment method is available for the current online/offline state.


## Main Flow

```text
Scan barcode/search SKU → Resolve variant → Add to cart → Review total → Pay → Create sale/payment/stock movement/receipt → Complete
```

## Detailed Steps

| Step | Actor / System | Action | Validation / Rule | Result |
|---:|---|---|---|---|
| 1 | Cashier | Scans barcode or searches product/SKU | Variant must be active and sellable in POS | Variant appears in cart |
| 2 | System | Resolves price and tax | Price list, tax class/rate, and channel must match | Line price calculated |
| 3 | Cashier | Adjusts quantity if needed | Quantity must be valid and stock rules checked | Cart total updates |
| 4 | Cashier | Taps Pay | Till session must be open | Payment screen opens |
| 5 | System | Captures allowed payment | Payment method must be enabled and compatible with online/offline state | Payment recorded |
| 6 | Backend | Completes sale | Sale totals, payment allocation, and stock movement must be consistent | Sale completed |
| 7 | System | Generates receipt | Receipt payload frozen for sale | Printed/digital receipt available |

## Alternate Flows

| Case | Trigger | System Behavior | User Outcome |
|---|---|---|---|
| Barcode not found | Scan does not match cached/server variant | Show search/manual lookup path | Cashier searches by name/SKU |
| Offline mode | Network unavailable | Use cached product/price data and offline-safe payment only | Sale queued for sync |
| Insufficient stock | Available stock check fails online | Block or require authorized override if configured | Cashier sees clear warning |
| Network payment selected offline | Card/wallet/QR requires network | Disable or mark unavailable | Cashier chooses cash/offline-safe method |

## Error and Recovery Behavior

| Error | Message / Handling | Recovery |
|---|---|---|
| Product unavailable | Item is inactive or not sellable in POS | Remove item or select another |
| Price missing | No valid price list item | Stop sale for that item; manager fixes price |
| Payment failure | Provider or validation failure | Retry, choose another method, or cancel payment |
| Sync pending | Sale completed offline | Show queued status and sync indicator |


## Permissions and Feature Access

| Action | Permission / Feature | Scope |
|---|---|---|
| Add item to POS cart | `pos.sale.create` / POS feature enabled | Tenant + outlet |
| Complete sale | `pos.sale.complete` | Tenant + outlet + till |
| Accept payment | Payment method feature enabled | Tenant + outlet + channel |
| Generate receipt | Receipt feature enabled | Tenant + outlet |


## Data Impact

| Data Area / Entity | Read | Create | Update | Notes |
|---|---:|---:|---:|---|
| `product_variants` | Yes | No | No | Barcode/SKU resolves to `variant_id` |
| `price_lists` / `price_list_items` | Yes | No | No | POS price selected by channel/outlet |
| `sales` | Yes | Yes | Yes | Sale header totals and status |
| `sale_lines` | No | Yes | No | Frozen line description and pricing snapshot |
| `payments` | No | Yes | Yes | Inbound sale payment |
| `sale_payment_allocations` | No | Yes | No | Links payment to sale |
| `stock_movements` | No | Yes | No | `sale_out` movement with positive quantity |
| `inventory_balances` | Yes | No | Yes | Projection updated after sale |
| `receipts` | No | Yes | No | Frozen receipt payload |


## Frontend Behavior

| UI Area | Behavior |
|---|---|
| Page / shell | `POSPage`, `ProductGridShell`, `CartShell`, `PaymentShell`, `ReceiptShell` |
| Primary action | Scanner input stays focused; Pay button is dominant |
| State owner | Zustand `cart.store.ts`, `till.store.ts`; orchestration in `cart.orchestrator.ts` |
| Server state | TanStack Query for product lookup, prices, and sync status |
| Error state | Cart remains visible; cashier can recover without losing sale |
| Success state | Cart clears only after sale completion or queued offline success |


## Backend Behavior

| Layer | Responsibility |
|---|---|
| API | Expose sale creation/completion, product lookup, payment, and receipt endpoints |
| Application | Validate tenant, session, variant, pricing, stock, payment, and transaction consistency |
| Domain | Sale cannot complete with invalid totals or unpaid amount |
| Infrastructure | Persist sale/payment/stock/receipt in one controlled transaction where online |


## Offline / Sync Behavior

| Area | Expected Behavior |
|---|---|
| Offline availability | Available for cached catalogue/pricing and offline-safe payment modes |
| Local storage | Active catalogue, pricing, cart, session, and pending transaction queue |
| Queue event | Completed offline sale with lines, payment, receipt payload, and device/session context |
| Auto sync | Upload queued sales in recorded order when online returns |
| Conflict handling | Stock/price/server conflicts logged; critical conflicts go to manager review |

## Audit and Reporting

- Completed sale contributes to daily sales, payment, tax, inventory, and receipt reports.
- Offline queued sale and sync result must be visible for manager review.
- Payment, stock movement, discount, and conflict events are audit-relevant.


## Completion Criteria

- [ ] Barcode scan can add active variant quickly.
- [ ] Cart total remains visible until completion.
- [ ] Sale uses variant-level pricing and stock.
- [ ] Cash/offline-safe payment works offline.
- [ ] Network-dependent payment is blocked offline.
- [ ] Receipt is generated with frozen sale payload.

