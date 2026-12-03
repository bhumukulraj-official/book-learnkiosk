# Testing and acceptance — LearnKiosk

Status: **cases defined; execution not yet recorded**. Use approved video/payment test accounts, synthetic course and students. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| LK-F1-P / LK-F1-F | Course/lessons | **Pass:** the creator publishes one valid course with ordered lessons and approved video references/public fields. | **Fail:** invalid price/video/order leaves the course unpublished; student/anonymous cannot edit or read unpublished references; cross-creator access is denied. |
| LK-F2-P / LK-F2-F | Verified checkout | **Pass:** a student completes provider-hosted test checkout and a verified callback creates one active enrollment/entitlement. | **Fail:** provider outage, invalid signature, amount/currency mismatch or duplicate reference leaves unverified state and grants no playback; student cannot mark paid; worker cannot approve refunds. |
| LK-F3-P / LK-F3-F | Signed playback | **Pass:** an entitled student receives a short-lived signed grant for the correct lesson and can play it. | **Fail:** unpaid/revoked/other student, unpublished lesson or expired/tampered grant receives no new playback; provider failure is retryable and does not complete the lesson; anonymous is denied. |
| LK-F4-P / LK-F4-F | Completion PDF | **Pass:** satisfying LK-04 issues one PDF with approved student/course/date/template/disclaimer fields. | **Fail:** incomplete progress shows remaining lessons and no certificate; render failure is retryable; student cannot alter rule/template/other progress; duplicate issue creates no second certificate. |

## Entitlement, progress and provider checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including unpublish, refund/revocation and re-enrollment.
- Replay payment callbacks, playback grants and completion jobs; confirm no duplicate enrollment, entitlement or certificate.
- Test expired/tampered playback grants, cross-student/course access, revoked entitlement and provider signing failure.
- Verify completion after course/lesson edits under LK-04 and certificate access after refund under LK-05.

## Security and operational checks

- Student sees only own enrollment/playback/progress/certificate; creator controls course/rules; worker cannot approve refunds; public sees only marketing fields.
- Video/provider secrets and unnecessary student/payment data are absent from logs/certificates; retention is verified.
- Staging smoke, backup restore and one representative course/checkout/enrollment/playback/progress/certificate verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, unpaid-access, entitlement, completion-integrity or data-loss defect is accepted. The creator approves F1–F4, providers/completion/refund/certificate rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Payment/entitlement evidence | Provider reference, verification, enrollment/entitlement and revocation result |
| Playback/completion evidence | Grant scope/expiry, progress rule and certificate version/retry |
| Handover | Accepted limitations, retention owner and client signatory |
