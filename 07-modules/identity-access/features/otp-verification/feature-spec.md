---
title: OTP Verification Feature Spec
module: identity-access
feature: otp-verification
owner: Backend / Identity
status: active
last_reviewed: 2026-04-30
tags:
  - otp
  - authentication
  - identity
  - feature-spec
source_documents:
  - Unified_Commerce_Database_Design_final_V2.docx
  - Unified_Commerce_Scope_V1.docx (Module 3.2)
---

# OTP Verification — Feature Spec

## Purpose

Provide secure OTP issuance and verification for customer login, phone verification, and password reset flows.

## Features to Build

- OTP channel configuration (SMS, email, WhatsApp)
- OTP purpose definition (customer_login, phone_verify, password_reset)
- OTP issuance with hash storage (never store plain OTP)
- OTP expiry enforcement
- OTP attempt tracking (limit brute-force attempts)
- OTP lock after max attempts (`locked_until`)
- OTP verification flow
- OTP cleanup (expired/verified records)
- Audit trail for OTP events

## Key Business Rules

| Rule | Behavior |
|---|---|
| Never store plain OTP. | Hash OTP before storing in `otp_verifications.otp_code_hash`. |
| OTP expires at `expires_at`. | Expired OTPs must be rejected even if unverified. |
| Max attempts enforced. | After `max_attempts` failures, set `locked_until`. |
| One active OTP per customer per purpose. | Application must invalidate previous active OTP when issuing new one. |
| OTP channel must be active. | Check `otp_channels.is_active` before issuing. |
| OTP purpose must be active. | Check `otp_purposes.is_active` before issuing. |

## Data Model

Tables: `otp_channels`, `otp_purposes`, `otp_verifications`

See: [../../03-data/entities/otp-identity-entities.md](../../03-data/entities/otp-identity-entities.md)

## OTP Issuance Flow

```
1. Customer requests OTP (login/verify/reset)
2. System checks: channel active, purpose active, customer status
3. System invalidates any existing active OTP for same purpose
4. System generates OTP, hashes it, stores in otp_verifications
5. System sends OTP to recipient via configured channel
6. Customer submits OTP
7. System checks: not expired, not locked, hash matches
8. On success: set is_verified = true, verified_at = now()
9. On failure: increment attempt_count; if >= max_attempts, set locked_until
```

## Acceptance Criteria

- [ ] OTP channels (SMS, email) can be configured.
- [ ] OTP purposes can be defined (login, verify, reset).
- [ ] OTP is hashed before storage; plain OTP is never persisted.
- [ ] OTP expires and is rejected after `expires_at`.
- [ ] After max failed attempts, OTP is locked until `locked_until`.
- [ ] Successful verification sets `is_verified = true`.
- [ ] Previous active OTPs for same purpose are invalidated on reissue.
- [ ] OTP events are traceable via audit logs.

## Related Files

- [../../03-data/entities/otp-identity-entities.md](../../03-data/entities/otp-identity-entities.md)
- [../../03-data/entities/customer-entities.md](../../03-data/entities/customer-entities.md)
