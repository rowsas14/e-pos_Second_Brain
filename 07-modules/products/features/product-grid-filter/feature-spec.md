---
title: "Product Grid & Category Filter Feature Specification"
folder: "07-modules/products/features/product-grid-filter/"
template_type: "feature-spec"
status: "active"
owner: "product-engineering"
last_reviewed: "2026-04-28"
tags: [feature-spec, unified-commerce, products, pos, catalog, ui]
---
# Product Grid & Category Filter Feature Specification

## 1. Purpose
Provide an intuitive, fast, and touch-friendly interface for cashiers to browse, search, and select products in the POS terminal. This is essential for items without barcodes or when the scanner is unavailable.

## 2. Related Documents
- [Scan Add Pay User Flow](../../../../08-user-flows/cashier/scan-add-pay.md)
- [POS UI Rules](../../../../06-frontend/pos-ui-rules.md)
- [React Architecture Rules](../../../../06-frontend/react-architecture-rules.md)
- [Feature History](./feature-history.md)

## 3. Problem Statement
1. Cashiers need a quick way to find products by category or name.
2. The grid must be responsive and handle large catalogs without lag.
3. Visual representation (images/colors) helps in rapid identification of items.

## 4. Scope
### In Scope
- [x] Product Grid UI (Responsive columns).
- [x] Category Filter Sidebar/Toolbar.
- [x] Search Bar (Name/SKU/Barcode).
- [x] Product Cards with image, name, price, and stock status.
- [x] Integration with `useProducts` and `useCategories` hooks.
- [x] Tenant-specific catalog filtering.

### Out of Scope
- [ ] Advanced product details modal (handled by a separate feature).
- [ ] Product creation/editing from the POS.
- [ ] Offline synchronization logic (handled by `core/offline`).

## 5. Actors and Permissions
| Actor / Role | Access Needed | Notes |
|---|---|---|
| Cashier | View Catalog | Browse and search products. |
| Manager | View Catalog | Same as cashier. |

## 6. Business Rules
1. **Catalog Binding**: Only products belonging to the active tenant/outlet catalog should be shown.
2. **Availability Check**: Only "sellable in POS" and "active" products should be displayed.
3. **Touch-First**: Category buttons and product cards must be large enough for finger taps.
4. **Fast Filtering**: Category switching and searching should be instantaneous (client-side filtering for small catalogs, server-side/cache-side for large).

## 7. User Workflow
1. Cashier opens the POS terminal.
2. Product Grid displays "All" products by default.
3. Cashier taps a Category (e.g., "Beverages").
4. Grid updates to show only beverages.
5. Cashier types in the Search bar.
6. Grid filters results in real-time.
7. Cashier taps a Product Card to add it to the cart.

## 8. Validation Rules
| Validation | Layer | Failure Behaviour |
|---|---|---|
| Active Status | Frontend | Do not render inactive items. |
| Price Existence | Frontend | Disable or show "No Price" if missing. |

## 12. Frontend Impact
| Frontend Area | Impact |
|---|---|
| `src/features/products/components/` | `ProductGrid.tsx`, `ProductCard.tsx`, `CategoryFilter.tsx`. |
| `src/features/products/hooks/` | Use `useProducts` and `useCategories`. |
| `src/pages/` | Update `POSPage.tsx` to include the grid shell. |

## 1 ACCEPTANCE CHECKLIST
- [ ] Categories are displayed correctly.
- [ ] Product Grid updates on category selection.
- [ ] Search bar filters the list.
- [ ] Product cards show name and price.
- [ ] UI is touch-friendly and fast.
