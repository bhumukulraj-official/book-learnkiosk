# Deployment, integrations and operations — LearnKiosk

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, video/payment provider, database, certificate storage or production URL exists yet. Runtime: one Next.js full-stack application with one hosted-video provider, one provider-hosted checkout, a bounded worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS and raw-body webhook support, one PostgreSQL database and private certificate-PDF storage.
- One approved hosted-video provider with video IDs, signed playback, allowed domains and sandbox (LK-01). One approved payment provider/hosted checkout with webhook (LK-02).
- Client creator supplies entitlement grant/revoke/playback expiry/refund interaction (LK-03), lesson-completion rule/progress/re-completion (LK-04), refund/revocation/certificate access (LK-05), certificate template/disclaimer/numbering/retention (LK-06), representative course/student/payment fixtures and acceptance signatory.
- The client pays video, payment, hosting, storage and transaction fees directly. No transcoder, DRM, card handling or accreditation account is required.

## Provider-specific readiness

Close LK-01 to LK-06 before activation. Verify the video and payment integration contracts in provider test modes: signed playback/domain restriction, hosted checkout, signed callback, entitlement grant/revoke, refund interaction and certificate generation. A payment or video failure must leave entitlement/playback/certificate unavailable or retryable, never falsely active or completed.

## Environment separation

Use separate synthetic development, staging and production courses, databases, video/payment modes and certificate prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `PLAYBACK_SIGNING_KEY` — application origin, PostgreSQL, creator/student sessions and signed playback.
- `VIDEO_PROVIDER`, `VIDEO_API_BASE_URL`, `VIDEO_API_KEY`, `VIDEO_SIGNING_KEY_ID`, `VIDEO_ALLOWED_DOMAINS` — approved hosted video/playback.
- `PAYMENT_PROVIDER`, `PAYMENT_API_BASE_URL`, `PAYMENT_KEY_ID`, `PAYMENT_KEY_SECRET`, `PAYMENT_WEBHOOK_SECRET`, `PAYMENT_CURRENCY` — approved checkout/callback.
- `ENTITLEMENT_GRANT_RULE`, `ENTITLEMENT_REVOKE_RULE`, `PLAYBACK_EXPIRY_SECONDS`, `REFUND_INTERACTION_RULE` — access behavior.
- `LESSON_COMPLETION_RULE`, `CERTIFICATE_TEMPLATE_VERSION`, `CERTIFICATE_NUMBER_PREFIX`, `CERTIFICATE_STORAGE_DIR` or `CERTIFICATE_BUCKET`, `CERTIFICATE_RETENTION_DAYS` — completion/certificate behavior.
- `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — recovery baseline and sanitized logging.

Never commit student progress/payment data, playback/payment keys, certificates or session secrets. Use synthetic courses/students until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js, PDF/certificate dependencies and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private certificate storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed worker with `npm run worker`. Configure video/payment test webhooks with raw-body signature verification where applicable. Run F1–F4 smoke and failure cases: denied video/domain, unpaid/mismatched checkout, revoked/refunded access, incomplete lesson and certificate failure.
4. Verify one paid enrollment, entitlement, signed playback, lesson-completion rule/progress, certificate PDF/number/disclaimer and refund/revocation. Replay payment callbacks and confirm no duplicate enrollment/certificate; confirm unpaid/refunded students cannot access content.
5. Deploy production only after client approval. Record version, migration, course/payment/certificate versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client creator/technical contact owns database/certificate backups, video/payment account recovery and student/progress retention. Proposed baseline until LK-06/LK-07 close: daily encrypted PostgreSQL and private-certificate backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Enrollment/progress/payment/certificate retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe video signing/playback failures, payment/callback errors, entitlement mismatches, completion/certificate failures, storage growth, database health and backup age. Alert through one client-approved channel without student/payment payloads or secrets. Track video/payment/hosting/storage usage against the approved cap and pause entitlement/certificate issue on repeated verification failure.

## Minimal incident runbook

- **Video/payment outage or expired credential:** pause checkout/entitlement/certificate issue, preserve pending work, rotate/re-authorize and reconcile idempotently; verify no duplicate enrollment/certificate.
- **Incorrect entitlement/completion:** revoke affected access, preserve payment/progress/rule evidence, obtain creator correction and identify affected students before restoring access.
- **Student/payment/certificate exposure:** revoke affected sessions/playback/certificate access/provider keys, stop public sharing, preserve sanitized evidence and notify the creator under the approved response process.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
