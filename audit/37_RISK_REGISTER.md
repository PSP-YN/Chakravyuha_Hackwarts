# Risk Register — KRISHI CONNECT 360

| ID | Risk | Severity | Mitigation |
|---|---|---|---|
| KC-R01 | Multi-sided marketplace never reaches local liquidity | Critical commercial | One commodity/cluster, concierge pilot and repeat buyer validation. |
| KC-R02 | Accepted offer is mistaken for settled transaction | High | Explicit statuses and independent evidence; no payment claims. |
| KC-R03 | Farmer net-realisation calculation omits costs or compares unlike units | High | Unit/grade matching and actual/quoted/estimated cost classification. |
| KC-R04 | Low-quality/fraudulent listings or offers | High | Moderation, participant reports, identity limitations and local support. |
| KC-R05 | Machinery overlap or unreliable service delivery | High | DB overlap guard, provider confirmation, cancellation/quality flow. |
| KC-R06 | FarmLoop material quality causes dispute or unsafe use | High | Participant disclosure, human review, no laboratory-certification claims. |
| KC-R07 | Transport damage, delay or missing evidence | High | Vehicle/route snapshots, private evidence, actor state machine and dispute process. |
| KC-R08 | FPO quantity/member misattribution | High | Atomic RPC, unique active member allocations and immutable contribution snapshots. |
| KC-R09 | Municipality contact stale or falsely implies public service | High | Official-source provenance, re-check owner, label enquiry not booking. |
| KC-R10 | Storage Guardian score creates false reassurance | Critical for grain safety claims | Advisory-only language, field calibration and explicit no-certification statements. |
| KC-R11 | Device key compromise or sensor fault | High | Hash-only key storage, revoke/rotate, HTTPS validation, local fault alarm. |
| KC-R12 | Participant address/location or private evidence exposure | High | Minimise precision, private Storage, signed URLs, RLS and retention/deletion. |
| KC-R13 | Local language misunderstanding | Medium/High | Fluent Kannada review with field users, not translation-only checks. |
| KC-R14 | Operating costs exceed any facilitation fee | High | Measure support and field cost per completed transaction before pricing. |
| KC-R15 | Unsubstantiated farmer-income or environmental impact claims | High | Matched baseline, comparable crop/grade/time, evidence and independent review. |

Severity is preliminary; residual risk needs live tests and field results.