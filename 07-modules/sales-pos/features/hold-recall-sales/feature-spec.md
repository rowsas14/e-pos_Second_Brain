---
title: "Hold and Recall Sales Feature Specification"
folder: "07-modules/sales-pos/features/hold-recall-sales/"
template_type: "feature-spec"
status: "draft"
owner: "product-engineering"
last_reviewed: "2026-04-27"
tags:
  - feature-spec
  - sales-pos
  - unified-commerce
  - e-pos
  - ecommerce
  - multi-tenant
---
# Hold and Recall Sales Feature Specification

## 1. Purpose
This feature allows a cashier to park an in-progress POS sale without completing payment so that the customer can address an interruption (e.g., forgotten wallet, adding more items) without blocking the checkout queue for other customers.

## 2. Related Documents
Read these before implementation or AI IDE code generation.

| Document | Link | Why it matters |
|---|---|---|
| Product Scope | [../../../../01-product/project-scope.md](../../../../01-product/project-scope.md) | Confirms approved scope. |
| System Overview | [../../../../02-architecture/system-overview.md](../../../../02-architecture/system-overview.md) | Explains platform structure. |
| Tenancy Model | [../../../../02-architecture/tenancy-model.md](../../../../02-architecture/tenancy-model.md) | Explains tenant isolation. |
| Database Overview | [../../../../03-data/database-overview.md](../../../../03-data/database-overview.md) | Explains schema rules. |
| Module Entities | [../../../../03-data/entities/pos-sales-entities.md](../../../../03-data/entities/pos-sales-entities.md) | Shows tables touched. |
| API Overview | [../../../../04-api/api-overview.md](../../../../04-api/api-overview.md) | Explains API rules. |
| Backend Overview | [../../../../05-backend/backend-overview.md](../../../../05-backend/backend-overview.md) | Explains backend boundaries. |
| Frontend Overview | [../../../../06-frontend/frontend-overview.md](../../../../06-frontend/frontend-overview.md) | Explains frontend boundaries. |
| Hold Sale User Flow | [../../../../08-user-flows/cashier/hold-sale.md](../../../../08-user-flows/cashier/hold-sale.md) | Shows hold workflow. |
| Recall Sale User Flow | [../../../../08-user-flows/cashier/recall-sale.md](../../../../08-user-flows/cashier/recall-sale.md) | Shows recall workflow. |
| Feature History | [./feature-history.md](./feature-history.md) | Tracks changes. |

## 3. Problem Statement
Describe the real problem this feature solves.
1. **Queue Blockage**: Without this feature, an interrupted transaction must either be cancelled (losing all scanned items) or remain on the screen, preventing the cashier from serving other customers.
2. **Operational Delay**: Re-scanning items for a returning customer is slow and prone to errors.
3. **Customer Frustration**: Losing a large cart due to a minor interruption creates a poor shopping experience.

## 4. Scope
### 4.1 In Scope
- [ ] Saving an active cart as a `suspended` sale.
- [ ] Listing held sales filtered by tenant, outlet, and session context.
- [ ] Recalling a suspended sale back into the active cart.
- [ ] Revalidating pricing and variant status upon recall.
- [ ] Support for holding/recalling while offline (local storage).
- [ ] Clearing the active cart immediately after a successful hold.

### 4.2 Out of Scope
- [ ] Transferring held sales between different outlets (unless specifically enabled via tenant settings).
- [ ] Holding sales that have already had partial payments applied (must void payments first).
- [ ] Automated expiration of held sales (Phase 1).

## 5. Actors and Permissions
| Actor / Role | Access Needed | Notes |
|---|---|---|
| Platform Admin | N/A | No direct operational role. |
| Tenant Admin | Configuration | Enable/disable feature and set recall policies. |
| Manager | Recall | Can recall any held sale in the outlet. |
| Cashier | Hold / Recall | Can hold own sales; recall based on outlet policy. |

| Access Item | Value |
|---|---|
| Permission codes | `pos.sale.hold`, `pos.sale.recall`, `pos.sale.update` |
| Feature capability / flag | `pos.sales.hold_recall` |
| Scope | `tenant / outlet / till` |
| Backend authorization required | `Yes` |

## 6. Business Rules
| Rule Area | Rule |
|---|---|
| Tenant isolation | Held sales must never be visible or accessible across different tenants. |
| Session Binding | By default, a held sale is bound to the till session where it was created. |
| Status Change | Status transitions from `open` -> `suspended` (on hold) -> `open` (on recall). |
| Cart Validation | Cart must not be empty to perform a hold. |
| Offline Storage | Held sales created offline must be stored in the local sync queue and local cache. |
| Pricing Snapshots | Pricing and tax details must be frozen at the time of hold, but revalidated upon recall. |
| Stock Protection | Holding a sale does not reserve inventory (Phase 1). Stock is checked again at recall/checkout. |

## 7. User Workflow
### 7.1 Main Success Flow (Hold)
1. Cashier scans items into the cart.
2. Customer requests to pause the transaction.
3. Cashier taps **Hold**.
4. System validates the cart and user permissions.
5. System saves the sale header with status `suspended` and clears the active cart.

### 7.2 Main Success Flow (Recall)
1. Cashier taps **Recall** from the quick actions.
2. System displays a list of held sales for the current outlet/session.
3. Cashier selects the desired sale.
4. System revalidates variant status and pricing.
5. System loads the items into the active cart.

## 8. Validation Rules
| Validation | Layer | Failure Behaviour |
|---|---|---|
| Empty Cart | Frontend | Disable **Hold** button. |
| Permission Check | Backend | Reject request with 403 Forbidden. |
| Tenant Ownership | Backend | Reject request if `tenant_id` mismatch. |
| Session Active | Backend | Cannot hold/recall for a closed till session. |
| Item Availability | Application | Flag items that are no longer sellable upon recall. |

## 9. Data Model Impact
| Entity / Table | Create | Read | Update | Delete | Notes |
|---|---:|---:|---:|---:|---|
| `sales` | No | Yes | Yes | No | Update status to `suspended`. |
| `sale_lines` | No | Yes | Yes | No | Lines remain associated with the sale. |
| `audit_logs` | Yes | No | No | No | Log the hold/recall event. |

Migration required: `No` (Status column already supports `suspended`).

## 10. API Impact
| API Area | Endpoint / Action | Notes |
|---|---|---|
| Update | `PATCH /pos/sales/{id}/hold` | Change status to suspended. |
| List | `GET /pos/sales/held` | List sales with `suspended` status for current outlet. |
| Update | `PATCH /pos/sales/{id}/recall` | Change status back to open/active. |

## 11. Backend Impact
| Layer | Impact |
|---|---|
| API / Presentation | Endpoints for holding, listing, and recalling sales. |
| Application | `HoldSaleCommand`, `RecallSaleCommand`, `GetHeldSalesQuery`. |
| Domain | Validation that only `open` sales can be held and only `suspended` sales recalled. |
| Infrastructure | Repository methods to filter by status and outlet. |

## 12. Frontend Impact
| Frontend Area | Impact |
|---|---|
| `features/sales/api/` | Hooks for `useHoldSale`, `useRecallSale`, `useHeldSales`. |
| `features/sales/components/` | `HeldSalesModal`, `HoldActionButton`. |
| `state/` | `cart.store.ts` logic to clear/rehydrate cart state. |
| `core/offline/` | Ensure local persistence of held carts for offline use. |

## 13. Offline / Sync Impact
Offline impact: `Yes`
| Item | Rule |
|---|---|
| Offline action allowed? | Yes |
| Queue required? | Yes (if syncing to server) |
| Sync order important? | Yes |
| Idempotency key required? | Yes |
| Conflict possible? | Yes |
| Manager review required? | No (unless price change policy triggers it) |
| Audit required? | Yes |

## 14. Audit and Reporting Impact
| Area | Required? | Notes |
|---|---:|---:|
| Audit log | Yes | Track who held/recalled the sale. |
| Daily sales report | No | Held sales should not count towards revenue. |
| Inventory report | No | No stock movement until completion. |

## 15. Acceptance Checklist
- [ ] Only same-tenant held sales are visible.
- [ ] Held sale can be restored without losing current cart unexpectedly.
- [ ] Recalled lines are revalidated.
- [ ] Cart clears immediately after hold.

## 16. Open Questions
| Question | Owner | Needed Before |
|---|---|---|
| Should we allow recalling a sale across different tills in the same outlet? | Product | Backend Implementation |
| How long should a held sale remain in the system before being voided? | Product | Phase 2 Cleanup |
