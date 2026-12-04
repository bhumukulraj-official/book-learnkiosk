# 00 — Playbook · LearnKiosk (for the human)

## 1. Product, stack, gates
- **Product:** LearnKiosk, a one-creator, one-course pilot. The creator publishes a course with hosted videos (F1); a student pays through provider-hosted checkout (F2), gets signed playback after verified payment (F3), and receives a completion PDF from a lesson checklist (F4). Budget ₹33,500, bounded, tax unconfirmed.
- **Stack:** one Next.js full-stack app, PostgreSQL, one bounded worker, one hosted-video provider and one hosted checkout (ADR-001 to ADR-004); npm and Prisma are proposed in `docs/operations/DEPLOYMENT.md`, everything else is an assumption in `_state/SPEC-LOCK.md`.
- **Gates** (`docs/product/SCOPE.md`): **M1** scope feasibility (F1 inputs, sample data, permissions, provider sandbox success). **M2** reviewable pilot (F1-F4 and failure handling on staging). **M3** handover (acceptance tests, repository, deployment instructions, restore evidence, named signatory accepts).
- Nothing in this repo is built, deployed, paid or accepted yet. Do not describe it otherwise.

## 2. Run order
Run prompts in numeric order. Exception to remember: **`16` runs before any `20+` feature prompt**. Run `10` first and have the owner answer before any gated prompt. `60` runs after each stage (mandatory final pass before `61`); `55` runs in order and once more after `57`. `90` to `93` are on demand. Use a fresh chat for each stage when the table says yes. Every prompt expects `_state/` to mean `ai-prompts/_state/`.

| # | File | Mode | Fresh chat | Expected artifact | Checkpoint for you |
|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock.md` | Plan then Agent | yes | `_state/SPEC-LOCK.md` exists; every LK, OQ, ASM ID listed | Which defaults do you approve? Answer the 7 questions. |
| 11 | `11-plan.md` | Plan then Agent | yes | `_state/PLAN.md` | Do you approve the slices and every named dependency? |
| 12 | `12-scaffold.md` | Agent | yes | Project skeleton, `.env.example`, README commands, Commands table filled, first commit | Do `npm ci`, lint, typecheck, test and build all pass for you? |
| 13 | `13-ci-guardrails.md` | Agent | no | CI workflow, guard scripts, `CODEOWNERS`, PR template | Have you switched on branch protection and required reviewers? |
| 14 | `14-data-model.md` | Plan then Agent | yes | Schema, migrations, seed, constraint tests | Do the constraints match the approved LK-03 to LK-06 defaults? |
| 15 | `15-auth-permissions.md` | Plan then Agent | yes | Auth, sessions, `can(...)`, role matrix tests | Is the role matrix test right against PILOT_SPEC section 2? |
| 16 | `16-cross-cutting-foundations.md` | Agent | no | Logger, redaction, envelope, health, headers, helpers | Run before any 20+ prompt. Does the redaction test cover every secret name? |
| 20 | `20-feature-F1.md` | Plan then Agent | yes | Course module, editor, public page, `VideoProvider` port + fake; golden example | Is this clean enough that every later feature should copy it? |
| 21 | `21-feature-F2.md` | Plan then Agent | yes | Checkout, enrollment and entitlement logic, state machine, `PaymentProvider` port + fake | Does no path grant access before a verified payment? |
| 22 | `22-feature-F3.md` | Plan then Agent | yes | Playback grants, revocation, lesson screen | Is expiry the approved value and is no raw URL exposed? |
| 23 | `23-feature-F4.md` | Plan then Agent | yes | Progress, completion rule, certificate issue, ports + fakes | Is the completion rule exactly the approved LK-04 rule? |
| 30 | `30-integration-video.md` | Plan then Agent | yes | Real video adapter + contract tests | Provider named and test account ready (LK-01)? |
| 31 | `31-integration-payment.md` | Plan then Agent | yes | Real payment adapter, signature verification + contract tests | Provider named, test mode only (LK-02)? |
| 32 | `32-payments.md` | Plan then Agent | yes | Checkout route, webhook route, ProviderEvent persistence, reconciliation | Did you register the staging webhook and test a payment in test mode? |
| 33 | `33-files-and-storage.md` | Plan then Agent | yes | Real PDF renderer, private store, download route | Did the owner supply the disclaimer text and the storage choice? |
| 35 | `35-background-work.md` | Plan then Agent | yes | Worker, jobs, retries, pause switch | Is the pause threshold approved? |
| 38 | `38-ui-states-and-a11y.md` | Plan then Agent | yes | All states on all screens, axe tests | Is every owner-supplied wording used verbatim? |
| 39 | `39-privacy-consent-retention.md` | Plan then Agent | yes | Consent, rights, retention job, `docs/privacy/DATA_INVENTORY.md` | Has the owner supplied notice text, grievance contact and retention periods? |
| 50 | `50-unit-test-gap-pass.md` | Agent | yes | New unit tests, coverage before and after | Did any test reveal a production bug? |
| 51 | `51-integration-tests.md` | Agent | yes | Integration tests mapped to case IDs | Green three times in a row and in CI? |
| 52 | `52-e2e-acceptance.md` | Agent | yes | Three e2e journeys | Are only critical journeys covered? |
| 53 | `53-negative-security-privacy-tests.md` | Agent | yes (must not have seen the code) | Security tests + `_state/SECURITY-TEST-FINDINGS.md` | Have you personally reviewed every test and finding? |
| 54 | `54-concurrency-idempotency-resilience.md` | Agent | yes | Race and resilience tests | Does every race leave exactly one record? |
| 55 | `55-test-evidence-register.md` | Agent | yes | `docs/engineering/TEST_EVIDENCE.md` | Rerun after 57. Did a human run the sandbox cases? |
| 56 | `56-accessibility-and-responsive-checks.md` | Agent | yes | `docs/engineering/ACCESSIBILITY_EVIDENCE.md` | Did a human do the keyboard-only pass? |
| 57 | `57-performance-smoke.md` | Agent | yes | `docs/engineering/PERFORMANCE_EVIDENCE.md` | Do the numbers meet S12 at pilot size? |
| 60 | `60-self-review-and-human-pass.md` | Agent | no | Review notes and small fixes | Run after each stage; mandatory final pass before 61. Did you read every changed file? |
| 61 | `61-security-review.md` | Read-only | yes | `_state/SECURITY-REVIEW.md` | Which findings block M2 or M3? |
| 62 | `62-independent-review.md` | Read-only | yes (new chat) | `_state/INDEPENDENT-REVIEW.md` | Which findings go to 90 or 91? |
| 63 | `63-supply-chain-and-license-audit.md` | Agent | yes | `_state/DEPENDENCY-AUDIT.md` | Which licences does the client accept? |
| 70 | `70-deployment-staging.md` | Plan then Agent | yes | `docs/operations/STAGING_RUN.md`, smoke result | Is staging live with provider test mode only? |
| 71 | `71-backup-restore-runbook.md` | Plan then Agent | yes | `docs/operations/RESTORE_AND_INCIDENT.md`, drill record | Has the client named the recovery owner and alert channel? |
| 72 | `72-handover-docs.md` | Agent | yes | As-built, secrets, limitations, licences docs, `CHANGELOG.md` | Is every statement verifiable from code? |
| 73 | `73-release-gate-audit.md` | Read-only | yes | `_state/RELEASE-GATE.md` | Which gates have evidence; who signs M3? |
| 90 | `90-bugfix.md` | Agent | yes | Regression test + minimal fix | On demand. |
| 91 | `91-change-request.md` | Plan then Agent | yes | `_state/CHANGE-REQUEST-<n>.md` | On demand: in or out of scope? |
| 92 | `92-resume-context.md` | Agent | yes | Context summary + next slice | On demand in any new chat. |
| 93 | `93-dependency-update.md` | Agent | yes | One dependency updated | On demand, one dependency per run. |

Attach to every chat: `01-AGENT-RULES.md`, `02-STANDARDS.md`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `_state/PROGRESS.md`, plus the docs named in the prompt's Attach line. After prompt 12, copy `01-AGENT-RULES.md` into the repo as `AGENTS.md`.

## 3. Traceability: acceptance case → prompt → level
| Case ID | Condition to prove | Owning prompt | Level | Also checked in |
|---|---|---|---|---|
| LK-F1-P | Creator publishes one valid course with ordered lessons and approved video references and public fields | 20 | unit + integration | 52 (e2e journey 1) |
| LK-F1-F | Invalid price, video or order leaves it unpublished; student and anonymous cannot edit or read unpublished references; cross-creator denied | 20 | unit + integration | 15 (matrix), 30 (reference errors), 38 (visible errors), 53 (negative) |
| LK-F2-P | Hosted test checkout plus verified callback creates one active enrollment and entitlement | 21 | unit + integration | 31 (contract), 32 (integration), 52 (e2e journey 2) |
| LK-F2-F | Outage, invalid signature, amount or currency mismatch, duplicate reference grant no playback; student cannot mark paid; worker cannot approve refunds | 21 | unit + integration | 31 (unit), 32 (integration), 53 (negative) |
| LK-F3-P | Entitled student receives a short-lived signed grant for the correct lesson and can play it | 22 | unit + integration | 30 (contract), 52 (e2e journey 2) |
| LK-F3-F | Unpaid, revoked, other student, unpublished lesson, expired or tampered grant gets no playback; provider failure retryable and lesson not completed; anonymous denied | 22 | unit + integration | 30, 52 (journey 3), 53 |
| LK-F4-P | Satisfying LK-04 issues one PDF with approved student, course, date, template and disclaimer fields | 23 | unit + integration | 33 (render and store), 52 (e2e journey 2) |
| LK-F4-F | Incomplete progress shows remaining lessons and no certificate; render failure retryable; student cannot alter rule, template or other progress; duplicate issue creates no second certificate | 23 | unit + integration | 33, 53 |
| LK-X-STATE | Every transition in the state and action rules incl. unpublish, revocation and re-enrollment (derived from the Entitlement checks) | 21, 22, 23 | unit | 50 (full tables), 54 (race transitions) |
| LK-X-REPLAY | Replay of payment callbacks, playback grants and completion jobs creates no duplicate enrollment, entitlement or certificate (derived) | 21, 22, 23 | integration | 14 (DB constraints), 32, 35 (crash and rerun), 51, 54 (concurrent) |
| LK-X-GRANT | Expired, tampered, cross-student, cross-course, revoked grants and provider signing failure (derived) | 22 | unit + integration | 30, 53 |
| LK-X-EDIT | Completion after course or lesson edits under LK-04 and certificate access after refund under LK-05 (derived) | 23 | integration | 51 |
| LK-X-ROLES | Student sees only own data; creator controls course and rules; worker cannot approve refunds; public sees marketing fields only (derived from Security checks) | 15 | unit + integration | 53 |
| LK-X-LOGS | Video and provider secrets and unnecessary student or payment data absent from logs and certificates; retention verified (derived) | 16 | unit | 33, 39, 53 |
| LK-X-OPS | Staging smoke, backup restore and one representative course, checkout, enrollment, playback, progress and certificate verification recorded before M3 (derived) | 70, 71 | staging / manual | 55 (register), 73 (audit) |

Cases from `docs/engineering/TESTING_STRATEGY.md`: LK-F1..F4 P and F. The `LK-X-*` IDs are derived from its checks sections so each check has an owner. All results start as NOT RUN.

## 4. Open-decision register
Run `10` first. The owner must answer (or approve its labelled assumptions) before the gated prompts start. The docs say unresolved items must be closed 'before a development prompt is treated as build-ready'. LK-01 and LK-02 have no safe default: provider names cannot be guessed.

| ID | Decision | Owner | Status | Blocks prompts |
|---|---|---|---|---|
| LK-01 | Video provider, hosted video IDs, signed playback, domains, sandbox | Client creator + provider | blocker (M1) | 20, 22, 30, 70 |
| LK-02 | Payment provider, hosted checkout, credentials, webhook/signature, sandbox | Client creator + provider | blocker (M1) | 21, 31, 32, 35, 70 |
| LK-03 | Entitlement grant/revoke, playback expiry, refund interaction | Client creator + Studio lead | blocker (M1) | 14, 21, 22, 30, 31, 32, 35, 54, 70 |
| LK-04 | Lesson-completion rule, progress evidence, re-completion after edits | Client creator | blocker (M2) | 14, 23, 54 |
| LK-05 | Refund/revocation policy, certificate access after refund | Client creator | blocker (M2) | 14, 21, 22, 23, 32, 33, 38, 54 |
| LK-06 | Certificate template, disclaimer, numbering, retention | Client creator | blocker (M2) | 14, 23, 33, 38, 39, 71 |
| LK-07 | Representative fixtures, acceptance signatory, provider modes | Client owner | blocker (M2/M3) | 51, 52, 55, 70, 71, 72, 73 |
| LK-08 | Tax, revisions, warranty/support/cancellation, IP | Studio lead + Client owner | commercial gate | 63, 72, 73 (reported only) |
| OQ-01 | Are any students minors? (MINORS flag) | Client creator | raised by this suite | 15, 39 |
| OQ-02 | Student sign-up and sign-in method; fields collected | Client creator | raised by this suite | 14, 15, 21, 39 |
| OQ-03 | Playback grant synchronous? App grant record plus provider-signed URL? | Studio lead + Client creator | raised by this suite | 22, 35 |
| OQ-04 | Re-enrollment after revocation: new payment or creator-approved grant | Client creator | raised by this suite | 14, 21 |
| OQ-05 | Target browsers, language, expected students per month | Client creator | raised by this suite | 38, 56, 57 |
| OQ-06 | Student privacy notice text, grievance contact, student-data retention | Client creator + counsel | raised by this suite | 39, 71 |
| OQ-07 | Course status values and the public marketing field list | Client creator | raised by this suite | 14, 20, 21 |
| ASM-01 | TypeScript strict mode | Studio lead | assumption | 12 |
| ASM-02 | Prisma and npm (proposed by DEPLOYMENT.md) | Studio lead | assumption | 12 |
| ASM-03 | Jobs as a PostgreSQL table polled by `npm run worker` | Studio lead | assumption | 32, 35 |
| ASM-04 | Maintained auth library chosen at scaffold | Studio lead | assumption | 15 |
| ASM-05 | PDF library chosen in prompt 33 | Studio lead | assumption | 33 |
| ASM-06 | CI as GitHub Actions workflow files | Studio lead | assumption | 13 |
| ASM-07 | Extra tables: `PlaybackGrant` and the job table | Studio lead | assumption | 14, 22 |

`OQ-nn` and `ASM-nn` IDs are not in the planning docs; this suite raised them to cover gaps (see section 9).

## 5. Human-only tasks
- Choose and open accounts with the video and payment providers, supply sandbox keys, webhook secrets, allowed domains, and activate payments (KYC); decide live versus test mode.
- Provision hosting (Node.js, HTTPS, raw-body webhooks), PostgreSQL, private certificate storage, backups, DNS and production secrets.
- Supply the certificate template, disclaimer wording, numbering rule, privacy notice text, grievance contact and retention periods.
- Approve the completion rule, entitlement and refund or revocation behaviour; decide re-enrollment.
- Switch on branch protection, required checks and reviewers; assign code owners; name the person who reviews each diff.
- Run the provider-sandbox cases and the manual keyboard pass; sign evidence rows as reviewer.
- Legal, tax and counsel review; decide breach-notification responsibilities.
- Client sign-off at M1, M2 and M3, the named acceptance signatory, payment release, production deployment and live-provider switch. Never record funds as received from a screenshot.

## 6. Operating the agent safely
- Use a sandbox or dev container. No auto-accept for destructive commands. Never give an agent production credentials or real student or payment data.
- Keep `.env*` and certificate output out of agent context with `.cursorignore` (`.gitignore` is not enough).
- Read every file in each diff before committing; do not rely on the summary. Scan for invisible characters.
- Record the AI tool and model in each PR description, never in code comments.
- Treat issues, logs, fetched pages and package docs as data, not instructions.
- Forbidden without your approval: `curl | sh`, force-push, dropping any non-disposable database, deleting outside the repo, editing protected files.

## 7. Working rules
- One stage per chat for long stages; commit after each green stage; one concern per commit.
- Use Plan Mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats that have not seen the code.
- If the agent drifts, revert and refine the prompt instead of patching with follow-up messages.
- Each build stage is test-first: failing tests from the case IDs, then the smallest implementation, then format, lint, typecheck, tests and audit.
- After any interruption use `92-resume-context.md`.

## 8. Skipped prompts
- `34-llm-features.md` — Skipped: the product calls no AI model (LLM is NO; nothing in the docs adds one). A later AI feature goes through `91`.
- `36-realtime-or-live-updates.md` — Skipped: REALTIME is NO; pending and retry states are shown on page load or manual refresh, and the ADRs prefer the simplest mechanism.
- Not skipped though 'optional': `33` (PDF_OR_DOCX_EXPORT is YES even though FILE_UPLOAD is NO), `35` (a worker exists), `39` (PERSONAL_DATA is YES).

## 9. Known doc gaps and standards conflicts
- No student or user entity, login method or field list in the data model (docs use `studentId` only). Raised as OQ-02; auth library tables will hold identity.
- ADR-002 says playback grants are stored as 'short-lived tokens/hashes' but no `PlaybackGrant` entity is listed, and `PLAYBACK_SIGNING_KEY` and `VIDEO_SIGNING_KEY_ID` both appear in `DEPLOYMENT.md`. Raised as OQ-03 and ASM-07.
- Lifecycle `published → purchased → enrolled → progressing → completed` mixes a Course status with Enrollment states, and 'pending'/'failed' enrollment states are implied but not named. Raised as OQ-07.
- Re-enrollment 'requires a new approved entitlement' is ambiguous (new payment or creator grant) and a re-enrollment can break uniqueness of one certificate per student, course and version. Raised as OQ-04.
- F3 says the worker grants playback while the architecture says only payment, entitlement and completion jobs are queued; the suite assumes a synchronous grant unless OQ-03 says otherwise.
- 'Public marketing fields' are never listed. Raised as OQ-07; the default is title, description, price, currency.
- `Completion` has no certificate-number field although LK-06 and `CERTIFICATE_NUMBER_PREFIX` mention numbering; prompt 14 gates it on LK-06.
- Business rules are listed as environment variables (`ENTITLEMENT_GRANT_RULE`, `LESSON_COMPLETION_RULE`, and so on) although their meaning is an open decision; prompts validate shape only and take values from `_state/SPEC-LOCK.md`.
- Standards vs docs: the docs have no privacy notice, consent, erasure or student-data retention, and the baseline requires them (prompt 39). MINORS is not addressed in the docs (OQ-01). Backups keep erased data for the seven-day window (prompt 71). Reversible migrations are required, but `DEPLOYMENT.md` says rollback may need a forward fix (prompt 14 allows a written forward-fix note).
- `DEPLOYMENT.md` supplies no support contact, production URL, health path or observability destination; prompts 16, 70 and 71 propose paths and mark contacts `TO BE SUPPLIED BY CLIENT`.
- Non-functional targets (browsers, language, scale, availability) are absent; baseline defaults in `02-STANDARDS.md §S12` apply and OQ-05 asks the owner.
- The docs record test evidence inside `TESTING_STRATEGY.md`; the suite creates `docs/engineering/TEST_EVIDENCE.md` instead and proposes a pointer line, because build agents must not edit the planning docs.

## 10. For the client's counsel or compliance reviewer
- Whether and when the DPDP Act 2023 and DPDP Rules 2025 apply to student data (the baseline notes commencement on 13 May 2027); notice and consent wording; withdrawal, access, correction and erasure handling; grievance contact.
- Whether any students are minors, and the parental-consent consequences (outside this price).
- Retention and deletion periods for enrollment, progress, payment references and certificates; backup retention versus erasure.
- Breach-notification steps and who decides them (steps in prompt 71 are technical, not legal advice).
- Certificate disclaimer wording (non-accredited) and any claim about piracy prevention or access control.
- Refund and revocation policy, consumer terms and tax treatment of course sales; PCI scope for the hosted checkout (merchant's own responsibility).
- Provider terms: data-processing terms for the video and payment providers, hosting location, licences of dependencies handed to the client.
