# ADR-003 — Creator and enrolled-student authorization

- **Status:** Accepted
- **Context:** The creator controls the course and completion rules, while students must only access their own active enrollment, playback and certificate.
- **Decision:** Use one maintained authentication mechanism with secure sessions and course-scoped authorization. Creator manages course/price/lessons/template/refund decisions. Students access only own checkout/enrollment, entitled lessons and completion. Worker may verify payments/grant/revoke/sign/render but cannot approve refunds or change rules. Public routes expose only published marketing fields.
- **Consequences:** No public video URLs or cross-student access are built. The client must own student offboarding and provider credentials. Multi-instructor or public sharing needs a new ADR and price.
