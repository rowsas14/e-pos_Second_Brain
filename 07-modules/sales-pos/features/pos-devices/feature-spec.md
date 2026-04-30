---
title: POS Device and Terminal Management Feature Spec
module: sales-pos
feature: pos-devices
owner: Backend / POS
status: active
last_reviewed: 2026-04-30
tags:
  - pos-devices
  - terminal
  - hardware
  - feature-spec
source_documents:
  - Unified_Commerce_Scope_V1.docx (Module 3.7)
  - Unified_Commerce_Database_Design_final_V2.docx
---

# POS Device, Terminal and Hardware Management — Feature Spec

## Purpose

Support real retail counter operations by registering POS devices, assigning tills to devices, and configuring receipt printers and scanners per terminal.

## Phase 1 Scope

Phase 1 mandatory for multi-till and multi-device outlet setups.

## Features to Build

- POS device registration (device_code, device_name, device_type)
- Device assignment to outlet
- Till assignment to registered device
- Default receipt printer per device
- Scanner configuration and test mode
- Device status management (active, inactive, maintenance)
- Last seen tracking for devices
- Device listed in session and sale context
- Audit trail for device registration/modification

## Key Business Rules

| Rule | Behavior |
|---|---|
| Device must be registered before till assignment. | `pos_devices` row must exist before `tills.pos_device_id` can be set. |
| Device belongs to one outlet. | Cross-outlet device sharing is not allowed. |
| Till belongs to one outlet. | Till and device must share the same outlet and tenant. |
| Inactive/maintenance devices block session opening. | POS must check device status before allowing session open. |
| Device ID flows into sessions and sales. | `till_sessions.pos_device_id` and `sales.pos_device_id` must track device context. |

## Data Model

Relevant tables: `pos_devices`, `tills`, `till_sessions`, `sales`

See: [../../03-data/entities/pos-sales-entities.md](../../03-data/entities/pos-sales-entities.md)

## Step-by-Step Flow

1. Manager registers POS device with code, name, type, and outlet assignment.
2. Manager configures default receipt printer and scanner mode.
3. Manager assigns device to till (`tills.pos_device_id`).
4. Cashier opens session on the till — session records `pos_device_id`.
5. All sales from this session carry `pos_device_id` for traceability.
6. Manager can update device status or reassign device to different till.

## Acceptance Criteria

- [ ] POS device can be registered with code, name, and outlet assignment.
- [ ] Device code is unique within tenant.
- [ ] Till can be linked to a registered device.
- [ ] Session creation validates device status is `active`.
- [ ] Sales created from a session carry the correct `pos_device_id`.
- [ ] Device can be deactivated without deleting historical records.
- [ ] Manager can view all registered devices for an outlet.
- [ ] Receipt printer and scanner configuration are stored per device.

## Related Files

- [cash-drawer-session/feature-spec.md](../cash-drawer-session/feature-spec.md)
- [../../03-data/entities/pos-sales-entities.md](../../03-data/entities/pos-sales-entities.md)
