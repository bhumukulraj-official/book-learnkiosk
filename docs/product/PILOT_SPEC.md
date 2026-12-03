# Pilot specification — LearnKiosk

Status: **Proposed for client confirmation**. Price: **₹33,500**. Buyer: independent course creator. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Independent creators sell lessons through video links and manual payment reconciliation, then cannot control access reliably. The buyer is one course creator; the buyer pays the studio **₹33,500** and pays video, payment, hosting and transaction fees directly. Today the creator shares unlisted videos, checks payments manually and sends completion notes. The job is to publish one course with hosted videos, use verified hosted checkout, grant enrolled students signed playback and issue a completion PDF from a lesson checklist. The buyer can show a paid course, controlled playback and completion evidence without a marketplace. Success means F1–F4 pass, unpaid/refunded users lack entitlement, playback is signed/scoped, completion follows the approved rule and no DRM/accreditation claim is made.

Current cost baseline to confirm before M1: courses/students/sales per month, manual payment/access/completion administration minutes, video/payment fees and current platform spend. No numeric revenue, completion or admin-time improvement is claimed.

### Constraints and assumptions

One creator, one course, one video provider, one payment provider, one completion template and one production environment. No multi-instructor marketplace, DRM guarantee, proctored exams or accredited certification. The client supplies video/payment providers, webhook/entitlement, lesson-completion rule, certificate template/disclaimer and refund/revocation behavior.

## 2. FRD-level behavior

### Roles and permissions

- **Creator/admin:** manages course/lessons/video references, price, completion rule, certificate template and refund/revocation decisions; views enrollments.
- **Student/enrolled user:** accesses own checkout/enrollment, signed playback for entitled lessons and own completion PDF; cannot access other students or unpublished lessons.
- **Worker/service:** verifies payment callbacks, grants/revokes entitlement, issues signed playback and renders completion PDFs; cannot approve refunds or change course/completion rules.
- **Anonymous/public:** may view only published course marketing fields; no video playback, enrollment or certificate access.

### F1 — Publish one creator course with hosted videos

- **Actor:** Creator/admin.
- **Input:** course title/description/price/currency, lesson order/titles, hosted video IDs/references and publish action.
- **Output:** `Course` in `published` with ordered lessons and public marketing fields.
- **Validation:** required fields, positive price, valid video references, lesson order and provider access; only one course is allowed.
- **Empty state:** no course/lessons shows a create/publish action and no checkout/playback.
- **Error state:** invalid video/price/order leaves the course unpublished and shows field/provider errors.
- **Permission failure:** student/anonymous cannot create/edit/publish or read unpublished video references; cross-creator access is denied.

### F2 — Verified hosted payment checkout

- **Actor:** Student starts; worker verifies.
- **Input:** published course, student identity, provider-hosted checkout and callback/reference.
- **Output:** `Enrollment` in `purchased`/`enrolled` after verified payment, or a visible pending/failed state.
- **Validation:** provider signature, amount/currency/course match and unique provider reference; no card data touches the app.
- **Empty state:** no published/priced course shows no checkout action.
- **Error state:** provider unavailable, invalid signature, mismatch or duplicate reference leaves the enrollment unverified and grants no playback.
- **Permission failure:** student cannot mark paid or access another student's enrollment; worker cannot approve refunds; anonymous checkout uses only approved fields.

### F3 — Grant enrolled signed playback

- **Actor:** Worker grants; student plays.
- **Input:** active enrollment, lesson/video reference and signed playback policy.
- **Output:** short-lived signed playback URL/token scoped to student, course, lesson and expiry.
- **Validation:** entitlement is active and lesson belongs to the course; token expiry/scope and provider signing are enforced; no public video URL is exposed.
- **Empty state:** no enrollment/entitlement shows no playable lesson and the approved purchase path.
- **Error state:** provider signing/playback failure leaves a visible retry state and does not mark the lesson complete.
- **Permission failure:** student cannot access another student's entitlement, unpublished lessons or revoked access; anonymous playback is denied.

### F4 — Issue completion PDF from lesson checklist

- **Actor:** Student marks lessons complete under the rule; worker renders; creator configures.
- **Input:** lesson checklist/completion rule, student progress, certificate template/disclaimer and issue action.
- **Output:** `Completion` and PDF with student/course/date/template version and a non-accredited disclaimer.
- **Validation:** all required lessons satisfy LK-04, enrollment is active and template fields are approved; issue is idempotent by student + course + template version.
- **Empty state:** incomplete progress shows remaining lessons and no certificate.
- **Error state:** render failure leaves progress unchanged and shows a retryable certificate state; no false completion.
- **Permission failure:** student cannot alter the rule/template or another student's progress; worker cannot approve refunds; anonymous/cross-creator access is denied.

### State and action rules

`published → purchased → enrolled → progressing → completed`

- Course publish: `published`; unpublish removes public checkout but does not silently revoke existing entitlements.
- Verified payment: `published → purchased → enrolled` with active entitlement; unverified/failed payment grants no access.
- First lesson progress: `enrolled → progressing`; each completion is recorded against the lesson/version and student.
- All required lessons satisfy LK-04: `progressing → completed` and the completion PDF can be issued. Re-issue of the same version is idempotent.
- Refund/revocation under LK-05: entitlement becomes revoked and playback/certificate access follows the approved rule with audit; re-enrollment requires a new approved entitlement.
- Duplicate payment callbacks, playback grants and completion jobs are idempotent and cannot create duplicate enrollments/certificates.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| LK-01 | Video provider, hosted video IDs, signed playback, domains and sandbox | Client creator + provider | **Open — blocker** | M1; blocks F1/F3 |
| LK-02 | Payment provider, hosted checkout, credentials, webhook/signature and sandbox | Client creator + provider | **Open — blocker** | M1; blocks F2 |
| LK-03 | Entitlement grant/revoke, playback expiry and refund interaction | Client creator + Studio lead | **Open — blocker** | M1; blocks F2/F3 |
| LK-04 | Lesson-completion rule, progress evidence and re-completion after course edits | Client creator | **Open — blocker** | M2; blocks F4 |
| LK-05 | Refund/revocation policy and certificate access after refund | Client creator | **Open — blocker** | M2; blocks F3/F4 |
| LK-06 | Certificate PDF template, disclaimer, numbering and retention | Client creator | **Open — blocker** | M2; blocks F4 |
| LK-07 | Representative course/student/payment fixtures, acceptance signatory and provider modes | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| LK-08 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved video, payment, entitlement, completion, refund, certificate and acceptance-owner items must be closed before a development prompt is treated as build-ready.
