# Cybersecurity Audit — KRISHI CONNECT 360

**Assessment:** targeted review of architecture, two core migrations, grant-tightening migration, Edge Function and physical firmware. Not a penetration test.

## Positive controls documented/observed

- Browser uses Supabase publishable key only; secrets remain server-side.
- Identity comes from Auth; role should be trusted from protected app_metadata, never editable user_metadata.
- RLS and DB triggers are the security boundary; role-specific listing/offer and participant checks are documented.
- Offer state transitions and quantity acceptance are enforced by triggers/row locks.
- Transport evidence is private and path/read policies are participant-scoped in design docs.
- Municipality access is district-scoped and requires verified municipality profile.
- Device credentials are hash-stored, one-time returned and revocable.
- Physical firmware compile-time guards require telemetry enabled and a 64-character registered key; Wokwi builds cannot enable telemetry with production credentials.
- Firmware validates HTTPS certificate via included certificate bundle; local alarms operate offline.

## Findings and open security questions

- **KC-SEC-01 (High, release gate): live RLS/ACL not revalidated.** Repo QA explicitly says live two-account tests after migrations remain open. SQL unit/temporary DB checks do not prove deployed project state.
- **KC-SEC-02 (High): service-role Edge Function boundary.** The function is configured with verify_jwt=false and uses a server-side service key. This can be acceptable only if all routes strictly authenticate user/device and rate-limit before privileged writes. Validate every action branch and missing-secret failure in a deployed test project.
- **KC-SEC-03 (Medium): CORS wildcard.** The device function emits Access-Control-Allow-Origin: *. Authentication remains separate, but browser callers from arbitrary origins can reach the endpoint. Restrict to the web origin if only first-party browser simulation is needed; physical devices are not governed by browser CORS.
- **KC-SEC-04 (Medium): table grants must be interpreted with RLS and triggers.** The migrations explicitly revoke and re-grant privileges; inspect effective column/table grants on deployed Postgres, especially update fields and function EXECUTE ACL.
- **KC-SEC-05 (High): participant, location and economic data lifecycle.** The product handles addresses, locality, transaction and contact details. Retention, deletion/export, backup protection and breach exercises remain release gates.
- **KC-SEC-06 (Medium): source-linked directory freshness.** Municipality contacts and official source checks are time-sensitive. Add a scheduled owner/reverification date; do not treat a listed contact as a guaranteed service.
- **KC-SEC-07 (Medium): firmware supply-chain/physical installation.** Certificate rotation, ESP32 OTA/update method, device key rotation, secure enclosure, electrical protection and installation safety need field process.
- **KC-SEC-08 (Medium): sensor condition heuristic can be misinterpreted.** It is not grain moisture, mould detection, spoilage probability or food safety. Keep limitations prominent in UI and device docs.

## Threat model

Assets: user identities/contact, farm location, offers/prices, transaction records, municipality enquiries, private evidence, device keys, raw telemetry and sensor condition states. Threats: malicious participant, role spoofing, IDOR, forged offers/transition, storage evidence leak, spam/DoS, stale source directory, device-key theft, sensor fault/drift, physical tampering and misinterpretation of advisory score.

## Required security acceptance

Two real accounts across roles, RLS denies, private Storage tests, service-role function action matrix, revoked/invalid device key, rate limit, function CORS/origin, secret rotation, firmware credential isolation, migration replay, account deletion and backup restore. No live exploit test was performed.