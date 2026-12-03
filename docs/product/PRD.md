# Product requirements — LearnKiosk

Status: proposed for client confirmation. Budget envelope: ₹33,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Independent creators sell lessons through video links and manual payment reconciliation, then cannot control access reliably. The buyer is one course creator; the buyer pays the studio **₹33,500** and pays video, payment, hosting and transaction fees directly. Today the creator shares unlisted videos, checks payments manually and sends completion notes. The job is to publish one course with hosted videos, use verified hosted checkout, grant enrolled students signed playback and issue a completion PDF from a lesson checklist. The buyer can show a paid course, controlled playback and completion evidence without a marketplace.

## Users and intended result

- **Creator/admin:** manages course/lessons/video references, price, completion rule, certificate template and refund/revocation decisions.
- **Student/enrolled user:** accesses own checkout/enrollment, signed playback for entitled lessons and own completion PDF.
- **Worker/service:** verifies callbacks, grants/revokes entitlement, signs playback and renders completion PDFs; cannot approve refunds or change rules.
- **Anonymous/public:** sees only published course marketing fields. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Publish one creator course with ordered lessons and hosted video references.
2. **F2:** Use verified provider-hosted checkout and create enrollment/entitlement only after verified payment.
3. **F3:** Grant enrolled students short-lived signed playback scoped to student/course/lesson.
4. **F4:** Issue a versioned completion PDF from the approved lesson checklist and template/disclaimer.

## Main user journey

The creator publishes the course and lessons. A student pays through hosted checkout and a verified callback creates enrollment/entitlement. The student receives signed playback for entitled lessons and records progress. Satisfying the completion rule issues a PDF. Refund/revocation is an explicit creator decision; no DRM or accreditation claim is made.

Domain lifecycle proposal: `published → purchased → enrolled → progressing → completed`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove invalid/duplicate payment callbacks grant no access, playback grants expire/scope correctly, revoked users receive no new grant and completion is idempotent.
- Prove student/creator/worker/public permissions and refund/revocation behavior before go-live.
- No multi-instructor marketplace, DRM guarantee, proctored exam or accredited certification claim. Agree numeric targets using representative course/student fixtures before acceptance.

## Dependencies and launch constraints

- The client supplies video/payment providers, webhook/entitlement, lesson-completion rule, certificate template/disclaimer and refund/revocation behavior (`PILOT_SPEC.md` §3).
- One creator, one course, one video provider, one payment provider, one completion template and one production environment.
- No multi-instructor marketplace, DRM guarantee, proctored exams or accredited certification.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged creator/student access, verified payment callbacks, short-lived signed playback, private certificate storage, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable course/player screens. Baseline workload is one course, not a course marketplace. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. LK-01 through LK-07 are unresolved build/acceptance blockers; LK-08 is a commercial gate.
