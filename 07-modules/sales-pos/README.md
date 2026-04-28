---
title: "Sales POS Module Overview"
folder: "07-modules/sales-pos/"
status: "active"
owner: "product-engineering"
last_reviewed: "2026-04-27"
tags:
  - module-overview
  - sales-pos
  - e-pos
  - unified-commerce
---

# Sales POS Module Overview

## Purpose

The Sales POS module handles all in-store billing operations, till management, and cashier workflows. It is designed for fast, touchscreen-first, and barcode-first retail terminal operations.

## Features

| Feature | Description | Spec | History |
|---|---|---|---|
| **Till Sessions** | Open and close till sessions, manage float. | [Spec](./features/tills-sessions/feature-spec.md) | [History](./features/tills-sessions/feature-history.md) |
| **POS Checkout** | Barcode-first billing and checkout workflow. | [Spec](./features/pos-checkout/feature-spec.md) | [History](./features/pos-checkout/feature-history.md) |
| **Hold and Recall** | Park in-progress sales to serve other customers and recall them later. | [Spec](./features/hold-recall-sales/feature-spec.md) | [History](./features/hold-recall-sales/feature-history.md) |
| **Cash Movements** | Manage non-sale cash events like float add or safe drop. | [Spec](./features/cash-movements/feature-spec.md) | [History](./features/cash-movements/feature-history.md) |

## Related Documents

- [System Overview](../../02-architecture/system-overview.md)
- [POS UI Principles](../../06-frontend/pos-ui-principles.md)
- [POS Sales Entities](../../03-data/entities/pos-sales-entities.md)
- [Offline-First Architecture](../../02-architecture/offline-first-architecture.md)
