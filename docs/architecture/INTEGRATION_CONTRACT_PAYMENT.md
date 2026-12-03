# Integration contract — Payment provider (LearnKiosk)

Status: **proposed; provider and sandbox/live access not yet confirmed**. Owner: Client creator + Studio lead. Close LK-02/LK-03 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved provider-hosted checkout; outbound checkout creation and inbound payment callback/webhook. No card data touches LearnKiosk. |
| Sandbox vs live | Provider test mode and synthetic students first; live only after client approval. |
| Credentials / scopes | Server-side secret reference with minimum checkout/payment-read scopes; rotate at handover. Refund execution remains manual unless separately scoped. |
| Webhook/callback | Verify signature over the required raw payload, validate course/amount/currency/student reference, reject stale/replayed events and persist before acknowledging. |
| Idempotency | Unique provider payment/reference and provider event ID; replay returns the existing enrollment/entitlement and cannot duplicate access or certificates. |
| Failure / timeout | Provider unavailable, invalid signature, mismatch, timeout or rate limit leaves visible unverified state and grants no playback. |
| Retry | Bounded backoff for transient failures; permanent failures stop for creator review. Manual retry reuses the provider reference. |
| Refunds | Refund/revocation follows LK-05 and is recorded by the creator; provider refund execution is not implied. |
| Data limits | Store only approved student/enrollment/payment fields; logs and certificates exclude provider secrets and unnecessary payment data. |
