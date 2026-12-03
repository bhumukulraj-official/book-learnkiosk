# Handover — LearnKiosk

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹33,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for course/video, checkout, entitlement/playback and completion/certificate |
| Live/staging application and worker | Not deployed | HTTPS URL, creator/student access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Hosted video and payment providers | Not configured | Client-owned accounts, signed playback/checkout, sandbox/live evidence and rotated secrets |
| Private certificate storage | Not configured | PDF sample, numbering/disclaimer, access policy and retention |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named creator/owner signatory and approval date |

## Product-specific artifacts to verify

- One creator course with hosted video IDs, signed playback, allowed domains and no transcoder/DRM claim.
- Provider-hosted checkout with signed callback and verified amount/currency; unpaid/mismatched purchases receive no entitlement.
- Enrollment/entitlement grant/revoke, playback expiry and refund interaction evidence.
- Lesson-completion rule, progress evidence and re-completion behavior after course edits.
- Certificate PDF with template/disclaimer/numbering and refund/revocation access behavior; duplicate callbacks do not duplicate enrollment/certificates.
- Permission evidence: creator/student/worker/anonymous cannot access unauthorized courses, playback, progress or certificates.

## Open integration/compliance gates

- LK-01: video provider, hosted video IDs, signed playback, domains and sandbox — Client creator + provider — **Open — blocker**.
- LK-02: payment provider, hosted checkout, credentials, webhook/signature and sandbox — Client creator + provider — **Open — blocker**.
- LK-03: entitlement grant/revoke, playback expiry and refund interaction — Client creator + Studio lead — **Open — blocker**.
- LK-04: lesson-completion rule, progress evidence and re-completion after course edits — Client creator — **Open — blocker**.
- LK-05: refund/revocation policy and certificate access after refund — Client creator — **Open — blocker**.
- LK-06: certificate PDF template, disclaimer, numbering and retention — Client creator — **Open — blocker**.
- LK-07: representative course/student/payment fixtures, acceptance signatory and provider modes — Client owner — **Open — blocker**.
- LK-08: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, video/payment/course/certificate versions, synthetic fixtures, playback/certificate samples and known limitations. Invite the client to its own hosting, video and payment providers rather than emailing passwords. Rotate temporary provider/session secrets and remove developer access only after the client verifies checkout, entitlement, playback, completion/certificate and restore. Confirm enrollment/progress/payment/certificate export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider test/live modes, payment/entitlement/progress/certificate IDs, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed LearnKiosk one-course pilot for one creator**. Do not call it built, accredited or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed student/payment data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm video/payment/entitlement/completion/refund/certificate rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
