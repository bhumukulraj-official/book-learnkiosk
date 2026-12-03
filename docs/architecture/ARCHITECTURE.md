# Architecture — LearnKiosk

Status: proposed minimal design for the ₹33,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with one hosted-video provider, one provider-hosted checkout and a bounded worker.** Modules: creator identity/course/lessons → public course page → hosted checkout/payment verification → enrollment/entitlement → signed playback → lesson progress/completion rule → certificate PDF → refund/revocation/audit. Every mutation passes server-side validation and course/student scope authorization. No video transcoder, DRM, card handling or accreditation module exists.

Data flow: published course → hosted checkout → verified callback → active enrollment/entitlement → short-lived signed playback → progress → completion PDF. Payment/entitlement/completion jobs are queued/idempotent; course authoring and progress actions are synchronous. Provider failure leaves visible retry state and no unpaid access.

## Conceptual data model and access

- `Course(id,businessId,title,description,priceMinor,currency,status,completionRule,certificateTemplateVersion)` — Creator read/write/publish; Student/Public read published marketing fields; Worker read.
- `Lesson(id,courseId,title,order,videoRef,status,version)` — Creator read/write; Student read entitled published; Worker read. Video references are private.
- `Enrollment(id,courseId,studentId,providerReference,status,purchasedAt)` — Creator read; Student read own; Worker create/update from verified callback. Unique provider reference.
- `Entitlement(id,enrollmentId,status,grantedAt,revokedAt,reason)` — Creator read/revoke; Student read own; Worker create/update. One active entitlement under LK-03.
- `LessonProgress(id,enrollmentId,lessonId,status,completedAt,evidence)` — Creator read; Student read/write own under rule; Worker read. Unique enrollment + lesson.
- `Completion(id,enrollmentId,certificateVersion,status,fileKey,issuedAt)` — Creator read; Student read own; Worker create. Unique enrollment + certificate version.
- `ProviderEvent(id,businessId,provider,providerEventId,payloadHash,processedAt)` — Worker create; unique provider + event ID.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Creator read; service append. Redact student/provider/video secrets.

All entities carry stable IDs, business scope and created/updated timestamps. Money is integer minor units with currency. Enrollment, entitlement, progress and completion have uniqueness/version guards. Exact constraints/retention are implemented after LK-01 to LK-07 close.

## State flow and invariants

`published → purchased → enrolled → progressing → completed`

- Course publish: `published`; unpublish removes public checkout but does not silently revoke existing entitlements.
- Verified payment: `published → purchased → enrolled` with active entitlement; unverified/failed payment grants no access.
- First lesson progress: `enrolled → progressing`; each completion is recorded against lesson/version and student.
- All required lessons satisfy LK-04: `progressing → completed` and the completion PDF can be issued. Re-issue of the same version is idempotent.
- Refund/revocation under LK-05: entitlement becomes revoked and playback/certificate access follows the approved rule with audit; re-enrollment requires a new approved entitlement.
- Duplicate payment callbacks, playback grants and completion jobs are idempotent and cannot create duplicate enrollments/certificates.

Reject invalid transitions and stale versions. A failed provider action preserves retryable state and visible evidence.

## Security and privacy model

- Single-course scope. Every lesson, enrollment, entitlement, progress and completion query checks course/student ownership; public routes expose only published marketing fields.
- Use one maintained auth mechanism with secure sessions. Creator manages course/rules/refunds; students access own active entitlement/progress/certificate; worker cannot approve refunds or change rules.
- Verify payment callback signatures and persist before acknowledging. Validate entitlement, lesson membership, playback expiry and completion rule; parameterize database access.
- Keep video references/signing keys server-side and issue short-lived scoped playback grants. Store certificate PDFs privately. Record audit for payment, entitlement, playback, progress, completion, refund and denied attempts.
- Use provider test accounts and synthetic students until production approval. Agree retention/backup and offboarding before live sales.

## Product-specific safety / design decisions

- No playback entitlement before verified payment; unpaid/revoked users receive no new grant.
- Signed playback is short-lived and scoped; no DRM or offline-download guarantee is made.
- Completion follows the approved lesson checklist and is versioned/idempotent; no accredited certification claim.
- Refund/revocation is an explicit creator decision with audit; provider refund execution is not implied.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
