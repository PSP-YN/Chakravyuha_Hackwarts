# Database and Data Architecture — KRISHI CONNECT 360

## Data domains documented

- `user_profiles`: participant type, profile fields, language, verification and consent version.
- `market_listings`, `market_offers`: produce, machinery, by-product and transport listings/offers.
- Machinery bookings, immutable booking events and private evidence.
- FarmLoop processor acceptances and material quality checks.
- Transport jobs/events and route/vehicle snapshots.
- FPO member register and attributed aggregate-lot contributions.
- Municipality contacts, service enquiries and immutable enquiry events.
- Participant notifications/reports, disputes, moderation and platform audit events.
- Storage Guardian device registry, hashed device keys and readings.

## Positive design signals

- UUID identities, Supabase Auth references, integer paise and explicit quantity units.
- RLS on exposed data and role-specific listing/offer policy.
- Offer state transitions enforced in triggers; accepted quantity bounded and listing row locked to serialise acceptance.
- Machinery booking overlap checks at database boundary.
- Transport job created exactly once when offer accepted; actor-specific state progression and requester delivery confirmation.
- FPO aggregate RPC validates unique active member contributions and sum equality, preserving member identity snapshots.
- Municipality contacts/enquiries are source-linked and district-scoped.
- Device keys stored as SHA-256 hashes and revoked with device; telemetry has interval/hourly controls.

## Migration observations

42 timestamped migrations are present in `supabase/migrations/`. They form an unusually large migration set for a new pilot but document iterative tightening and expanded workflows. A clean-install replay and live production migration-history comparison are still required.

## Data integrity risks

- Participant-reported fulfilment/proceeds must remain separate from verified settlement.
- All unit conversions across quintal/kg/tonne/hour/acre/trip/lot must be explicit; never compare unlike quantities.
- Directory contact and policy-consent versions become stale and need a refresh/expiry owner.
- Municipality district/taluk validation must be checked for spelling and boundary data, not just text equality.
- Storage condition scores are heuristics; raw readings, simulator flags and calibration provenance must be retained separately.
- Verify storage evidence path authorization and signed URL expiry with two real accounts.
- Data retention/deletion and account export must not erase legally required immutable financial/event evidence without a documented policy.

No deployed database or live SQL ACL was queried in this audit.