# Cost — LearnKiosk

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹33,500
- Total in paise for payment APIs: 3350000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹6,700 | 670000 |
| Implement the approved pilot workflow | ₹18,425 | 1842500 |
| Acceptance tests and defect corrections | ₹5,025 | 502500 |
| Deployment instructions and handover | ₹3,350 | 335000 |
| **Total** | **₹33,500** | **3350000** |

## Payment schedule
- Advance, on accepted quote: ₹16,750 (1675000 paise)
- Final, on the agreed review gate: ₹16,750 (1675000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Multi-instructor marketplace, DRM guarantee, proctored exams, accredited certification. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| LK-01 video provider/IDs/signed playback/domains/sandbox | Client creator + provider | Open — blocker | M1; blocks video/playback |
| LK-02 payment provider/checkout/webhook/sandbox | Client creator + provider | Open — blocker | M1; blocks payment |
| LK-03 entitlement grant/revoke/playback expiry/refund | Client creator + Studio lead | Open — blocker | M1; blocks access |
| LK-04 lesson completion/progress/re-completion | Client creator | Open — blocker | M2; blocks completion |
| LK-05 refund/revocation/certificate access | Client creator | Open — blocker | M2; blocks access/certificate |
| LK-06 certificate template/disclaimer/numbering/retention | Client creator | Open — blocker | M2; blocks certificate |
| LK-07 course/student/payment fixtures, acceptance signatory and provider modes | Client owner | Open — blocker | M2/M3; blocks acceptance |
| LK-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
