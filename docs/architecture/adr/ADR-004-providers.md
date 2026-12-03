# ADR-004 — Verified payment entitlement and signed playback

- **Status:** Accepted
- **Context:** Payment callbacks and video URLs can be replayed or shared. Entitlement must be server-controlled and revocable, without claiming DRM.
- **Decision:** Verify payment callback signatures over the required payload and persist unique provider references before acknowledging. Grant entitlement only after verified payment. Issue short-lived provider-signed playback URLs scoped to student/course/lesson/expiry and record grant metadata. Refund/revocation is an explicit creator decision that disables future entitlement/playback under LK-05. Completion PDFs are versioned and idempotent.
- **Consequences:** Unpaid/revoked users cannot obtain new playback grants, though no DRM guarantee is made. Provider outages leave visible retry state. Offline downloads, DRM or automated refunds require new scope and provider/legal review.
