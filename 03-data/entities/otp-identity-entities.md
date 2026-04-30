---
title: OTP Identity Entities
owner: Architecture / Data
status: active
last_reviewed: 2026-04-30
tags:
  - database
  - entities
  - otp
  - authentication
  - customer-identity
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
---

# OTP Identity Entities

## Module
7. Customer, Cart and E-Commerce Orders (OTP sub-section)

## Tables
`otp_channels`, `otp_purposes`, `otp_verifications`

---

## otp_channels

**Purpose:** Reference values for OTP delivery channels.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| code | varchar(40) | NOT NULL UNIQUE | e.g., `sms`, `email`, `whatsapp`. |
| label | varchar(100) | NOT NULL | Display label. |
| is_active | boolean | NOT NULL DEFAULT true | Whether this channel is currently active. |

**Rules:**
- Lookup/reference table. Do not modify without a platform-level decision.
- OTP channel code must be used in `otp_verifications.otp_channel_id`.

---

## otp_purposes

**Purpose:** Reference values for OTP purpose codes.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| code | varchar(60) | NOT NULL UNIQUE | e.g., `customer_login`, `phone_verify`, `password_reset`. |
| label | varchar(100) | NOT NULL | Display label. |
| is_active | boolean | NOT NULL DEFAULT true | Whether this purpose is currently active. |

**Rules:**
- Lookup/reference table. Purpose codes drive backend validation logic.
- Do not invent ad-hoc OTP purposes in application code; register them here.

---

## otp_verifications

**Purpose:** OTP issuance, attempt tracking, and verification history for tenant users and customers.

| Column | Type | Constraint | Note |
|---|---|---|---|
| id | uuid | PK | Primary key. |
| tenant_id | uuid | NOT NULL FK | References `tenants(id)`. |
| target_type | varchar(40) | NOT NULL CHECK | `customer`, `staff_user`. Identifies who owns this OTP. |
| target_id | uuid | NOT NULL | References `customers(id)` or `users(id)` depending on `target_type`. |
| otp_channel_id | uuid | NOT NULL FK | References `otp_channels(id)`. |
| otp_purpose_id | uuid | NOT NULL FK | References `otp_purposes(id)`. |
| recipient | varchar(200) | NOT NULL | Phone or email the OTP was sent to. |
| otp_code_hash | varchar(255) | NOT NULL | Hashed OTP code; never store plain OTP. |
| expires_at | timestamptz | NOT NULL | OTP expiry timestamp. |
| is_verified | boolean | NOT NULL DEFAULT false | Set to true when OTP is verified. |
| verified_at | timestamptz | NULL | Timestamp of successful verification. |
| attempt_count | int | NOT NULL DEFAULT 0 | Number of failed attempts. |
| max_attempts | int | NOT NULL | Maximum allowed attempts before lock. |
| locked_until | timestamptz | NULL | Locked until this time after too many failures. |
| created_at | timestamptz | NOT NULL | Issuance time. |

**Rules:**
- Never store plain OTP codes. Hash before storing.
- OTP expires after `expires_at`. Expired OTPs must be rejected even if unverified.
- After `max_attempts` failures, set `locked_until` to prevent abuse.
- `target_type` + `target_id` must match the authenticated context.
- UNIQUE (tenant_id, target_id, otp_purpose_id, is_verified=false) prevents multiple active OTPs for same purpose — enforce in application logic.
- Old verified/expired OTP records may be archived or deleted by a background cleanup job.

## Related Files

- [customer-entities.md](customer-entities.md)
- [identity-access-entities.md](identity-access-entities.md)
- [../../07-modules/identity-access/](../../07-modules/identity-access/)
