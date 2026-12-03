# Integration contract — Hosted video provider (LearnKiosk)

Status: **proposed; provider and sandbox/live access not yet confirmed**. Owner: Client creator + Studio lead. Close LK-01/LK-03 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved hosted-video provider; outbound video reference/signing requests and inbound playback by entitled students. No raw video hosting by LearnKiosk. |
| Sandbox vs live | Provider test account/private test videos first; live only after client approval. |
| Credentials / scopes | Server-side signing key/API secret reference with minimum playback/read scopes; rotate at handover. |
| Playback callback | If provider callbacks are used, verify signature and persist event ID before acknowledging; playback grant itself is server-authorized by active entitlement. |
| Idempotency | Grant key is enrollment + lesson + policy version; repeated requests return an equivalent valid grant and do not duplicate progress/completion. |
| Failure / timeout | Signing/provider outage leaves a visible retryable playback state and does not mark the lesson complete. |
| Retry | Bounded backoff for transient signing/API failures; permanent failures stop for creator review. |
| Access / expiry | Short-lived signed URL/token scoped to student, course, lesson and expiry; unpublished/revoked lessons receive no new grant. |
| Data limits | Store video IDs/references and grant metadata only; no unnecessary student data is sent to the provider. DRM/offline download is not promised. |
