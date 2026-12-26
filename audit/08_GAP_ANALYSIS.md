# Gap Analysis — KRISHI CONNECT 360

## P0 — Prove one operating loop and protect trust

- **KC-P0-01 — Too many sides for initial launch.** Seven participant roles and multiple transaction domains create a severe cold-start and support burden. Select one district, one crop/commodity and one transaction type before expansion.
- **KC-P0-02 — Real-account acceptance remains open.** The QA document records temporary Postgres/browser validation but lists real magic-link delivery, two-account live RLS acceptance, FPO/transport/municipality live workflows and physical storage telemetry as not yet verified.
- **KC-P0-03 — No payment/settlement.** Make accepted offer and participant-reported fulfilment semantics unmistakable; do not charge transaction commissions until completion and collection/settlement evidence can be reconciled.
- **KC-P0-04 — Trust operations are not just code.** Provider verification, municipality contact refresh, material quality disputes, moderation, cancellations and user support require named operational ownership.
- **KC-P0-05 — Impact measurement.** Establish baseline and matched comparison for net proceeds and savings; distinguish actual, quoted and estimated costs.

## P1 — Reliability and commercial readiness

- Re-run all domain tests, migration clean install, RLS matrix and two-account browser acceptance on the current release SHA.
- Complete production SMTP/magic link and account recovery.
- Run backup restore, data export/deletion, retention and incident exercise.
- Verify private Storage ACLs and signed URL expiry for booking/transport evidence.
- Revalidate AGMARKNET endpoint behavior, caching, freshness and official source attribution.
- Independently review official municipality contact records and district/taluk mappings before publication.
- Kannada translation review by fluent speakers and low-connectivity field usability tests.
- Complete provider scheduling, cancellation, dispute and support runbooks.

## P2 — Hardware and analytics

- Field-test Storage Guardian with calibrated instruments and protected installation; keep heuristic advisory-only.
- Do not market the grain score as spoilage probability, moisture, food safety or pest identification.
- Expand analytics only after reliable actual transaction/outcome data exists.
- Add payment rails only after legal, refund, settlement, reconciliation and support design.