# API and Integration Audit — KRISHI CONNECT 360

## Integration surface

- Supabase Auth for email magic-link identity.
- Supabase Postgres/PostgREST for listings, offers, bookings, FPO, transport, municipality and audit workflows.
- Supabase private Storage for booking/transport evidence and related attachments.
- Storage Guardian Edge Function for authenticated user device registration/simulation/revocation and per-device telemetry.
- AGMARKNET public reporting backend through a cached Next.js route.
- ESP32 Arduino/PlatformIO firmware with HTTPS and certificate validation.
- Wokwi and browser simulator with source=simulator provenance.

## Edge Function security design

Function configuration uses `verify_jwt=false`; the function validates bearer user tokens itself using Supabase Auth getUser, and separately validates device key for telemetry. It creates device keys using crypto.getRandomValues, stores SHA-256 hash and returns raw key once. Request body/ranges, device/profile status and telemetry limits are checked by the function/database workflow. CORS is wildcard for this endpoint; CORS is a browser access policy, not authentication. Confirm request rate and abuse controls are enforced server-side.

## AGMARKNET

Repository docs identify official public portal filters and last-week variety-wise price report endpoints. The proxy caches metadata for one hour and reports for 15 minutes, preserves upstream unit and labels observations as reference prices, not offers. It does not fabricate min/max when upstream report omits them. Current upstream availability and terms have not been rechecked in this audit.

## Integration risks

- Real magic-link delivery and redirects not yet accepted.
- AGMARKNET endpoint may change or throttle; cache and stale/unavailable states must be visible.
- Supabase Edge Function privileged service key requires server-only storage and key rotation.
- Physical firmware needs valid certificate bundle and local device key; never put production credentials into Wokwi/public sources.
- No payment gateway or government Farmer ID/land record integration is part of MVP.