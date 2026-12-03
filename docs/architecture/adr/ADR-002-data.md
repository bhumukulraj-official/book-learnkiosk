# ADR-002 — PostgreSQL for course, enrollment, entitlement and progress

- **Status:** Accepted
- **Context:** Only verified/active enrollments may receive playback, progress must be attributable, and payment/completion retries must not duplicate records.
- **Decision:** Use PostgreSQL for `Course`, `Lesson`, `Enrollment`, `Entitlement`, `LessonProgress`, `Completion`, `ProviderEvent` and `AuditEntry`. Enforce unique provider payment references, one active enrollment per student/course under the approved rule, unique student + lesson progress and unique student + course + certificate version. Store video references privately and playback grants as short-lived tokens/hashes.
- **Consequences:** Access and completion evidence is reproducible. The client must approve retention and refund/revocation rules. Exact constraints/indexes are set after LK-01 to LK-06 close.
