# Progress ledger · LearnKiosk

Skeleton. Build agents update it after each stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE (evidence: <commit or file>)`, `BLOCKED (<ID>)`. Case status values: `NOT RUN`, `PASS (<test file>)`, `FAIL (<test file>)`. Never mark a case PASS without a recorded run (see `docs/engineering/TEST_EVIDENCE.md` once it exists).

## Prompts

| Prompt | File | Stage | Status | Blocked by | Commit |
|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock.md` | Start | NOT STARTED |  |  |
| 11 | `11-plan.md` | Start | NOT STARTED |  |  |
| 12 | `12-scaffold.md` | Start | NOT STARTED |  |  |
| 13 | `13-ci-guardrails.md` | Start | NOT STARTED |  |  |
| 14 | `14-data-model.md` | Start | NOT STARTED |  |  |
| 15 | `15-auth-permissions.md` | Start | NOT STARTED |  |  |
| 16 | `16-cross-cutting-foundations.md` | Start | NOT STARTED |  |  |
| 20 | `20-feature-F1.md` | Build | NOT STARTED |  |  |
| 21 | `21-feature-F2.md` | Build | NOT STARTED |  |  |
| 22 | `22-feature-F3.md` | Build | NOT STARTED |  |  |
| 23 | `23-feature-F4.md` | Build | NOT STARTED |  |  |
| 30 | `30-integration-video.md` | Build | NOT STARTED |  |  |
| 31 | `31-integration-payment.md` | Build | NOT STARTED |  |  |
| 32 | `32-payments.md` | Build | NOT STARTED |  |  |
| 33 | `33-files-and-storage.md` | Build | NOT STARTED |  |  |
| 35 | `35-background-work.md` | Build | NOT STARTED |  |  |
| 38 | `38-ui-states-and-a11y.md` | Build | NOT STARTED |  |  |
| 39 | `39-privacy-consent-retention.md` | Build | NOT STARTED |  |  |
| 50 | `50-unit-test-gap-pass.md` | Test | NOT STARTED |  |  |
| 51 | `51-integration-tests.md` | Test | NOT STARTED |  |  |
| 52 | `52-e2e-acceptance.md` | Test | NOT STARTED |  |  |
| 53 | `53-negative-security-privacy-tests.md` | Test | NOT STARTED |  |  |
| 54 | `54-concurrency-idempotency-resilience.md` | Test | NOT STARTED |  |  |
| 55 | `55-test-evidence-register.md` | Test | NOT STARTED |  |  |
| 56 | `56-accessibility-and-responsive-checks.md` | Test | NOT STARTED |  |  |
| 57 | `57-performance-smoke.md` | Test | NOT STARTED |  |  |
| 60 | `60-self-review-and-human-pass.md` | Review | NOT STARTED |  |  |
| 61 | `61-security-review.md` | Review | NOT STARTED |  |  |
| 62 | `62-independent-review.md` | Review | NOT STARTED |  |  |
| 63 | `63-supply-chain-and-license-audit.md` | Review | NOT STARTED |  |  |
| 70 | `70-deployment-staging.md` | Ship | NOT STARTED |  |  |
| 71 | `71-backup-restore-runbook.md` | Ship | NOT STARTED |  |  |
| 72 | `72-handover-docs.md` | Ship | NOT STARTED |  |  |
| 73 | `73-release-gate-audit.md` | Ship | NOT STARTED |  |  |
| 90 | `90-bugfix.md` | Utility | NOT STARTED |  |  |
| 91 | `91-change-request.md` | Utility | NOT STARTED |  |  |
| 92 | `92-resume-context.md` | Utility | NOT STARTED |  |  |
| 93 | `93-dependency-update.md` | Utility | NOT STARTED |  |  |

Skipped by design: `34-llm-features.md` (LLM is NO), `36-realtime-or-live-updates.md` (REALTIME is NO).

## Acceptance cases

IDs LK-F1-P to LK-F4-F come from `docs/engineering/TESTING_STRATEGY.md`. IDs LK-X-* are derived from its 'Entitlement, progress and provider checks' and 'Security and operational checks' sections.

| Case ID | Condition to prove | Owning prompt | Level | Also checked in | Status |
|---|---|---|---|---|---|
| LK-F1-P | Creator publishes one valid course with ordered lessons and approved video references and public fields | 20 | unit + integration | 52 (e2e journey 1) | NOT RUN |
| LK-F1-F | Invalid price, video or order leaves it unpublished; student and anonymous cannot edit or read unpublished references; cross-creator denied | 20 | unit + integration | 15 (matrix), 30 (reference errors), 38 (visible errors), 53 (negative) | NOT RUN |
| LK-F2-P | Hosted test checkout plus verified callback creates one active enrollment and entitlement | 21 | unit + integration | 31 (contract), 32 (integration), 52 (e2e journey 2) | NOT RUN |
| LK-F2-F | Outage, invalid signature, amount or currency mismatch, duplicate reference grant no playback; student cannot mark paid; worker cannot approve refunds | 21 | unit + integration | 31 (unit), 32 (integration), 53 (negative) | NOT RUN |
| LK-F3-P | Entitled student receives a short-lived signed grant for the correct lesson and can play it | 22 | unit + integration | 30 (contract), 52 (e2e journey 2) | NOT RUN |
| LK-F3-F | Unpaid, revoked, other student, unpublished lesson, expired or tampered grant gets no playback; provider failure retryable and lesson not completed; anonymous denied | 22 | unit + integration | 30, 52 (journey 3), 53 | NOT RUN |
| LK-F4-P | Satisfying LK-04 issues one PDF with approved student, course, date, template and disclaimer fields | 23 | unit + integration | 33 (render and store), 52 (e2e journey 2) | NOT RUN |
| LK-F4-F | Incomplete progress shows remaining lessons and no certificate; render failure retryable; student cannot alter rule, template or other progress; duplicate issue creates no second certificate | 23 | unit + integration | 33, 53 | NOT RUN |
| LK-X-STATE | Every transition in the state and action rules incl. unpublish, revocation and re-enrollment (derived from the Entitlement checks) | 21, 22, 23 | unit | 50 (full tables), 54 (race transitions) | NOT RUN |
| LK-X-REPLAY | Replay of payment callbacks, playback grants and completion jobs creates no duplicate enrollment, entitlement or certificate (derived) | 21, 22, 23 | integration | 14 (DB constraints), 32, 35 (crash and rerun), 51, 54 (concurrent) | NOT RUN |
| LK-X-GRANT | Expired, tampered, cross-student, cross-course, revoked grants and provider signing failure (derived) | 22 | unit + integration | 30, 53 | NOT RUN |
| LK-X-EDIT | Completion after course or lesson edits under LK-04 and certificate access after refund under LK-05 (derived) | 23 | integration | 51 | NOT RUN |
| LK-X-ROLES | Student sees only own data; creator controls course and rules; worker cannot approve refunds; public sees marketing fields only (derived from Security checks) | 15 | unit + integration | 53 | NOT RUN |
| LK-X-LOGS | Video and provider secrets and unnecessary student or payment data absent from logs and certificates; retention verified (derived) | 16 | unit | 33, 39, 53 | NOT RUN |
| LK-X-OPS | Staging smoke, backup restore and one representative course, checkout, enrollment, playback, progress and certificate verification recorded before M3 (derived) | 70, 71 | staging / manual | 55 (register), 73 (audit) | NOT RUN |

## Decisions and deviations

_(empty; add one line per approved decision, assumption or deviation, with date, ID and who approved it)_
