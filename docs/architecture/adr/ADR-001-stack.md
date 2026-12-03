# ADR-001 — Next.js full-stack application with hosted video and checkout

- **Status:** Accepted
- **Context:** LearnKiosk needs a creator course UI, student enrollment/playback and completion PDFs for one course. Video hosting and payment should be provider-hosted rather than built in-house.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules, one hosted-video provider and one provider-hosted checkout. Use a bounded worker for payment verification, entitlement, signed playback and completion PDF rendering. Do not build a video transcoder, DRM or payment card handling.
- **Consequences:** One deployment fits ₹33,500. The client must approve both providers and hosting. A marketplace, DRM guarantee or proctored/accredited offering requires a new ADR and scope/price review.
