# Feature Inventory — KRISHI CONNECT 360

| Module | Capability | Source evidence | Status |
|---|---|---|---|
| KrishiMarket 360 | Produce listings, buyer offers, expected net realisation | Market schema, policies and UI | Implemented in code; live transaction not tested |
| AGMARKNET proxy | Public mandi reference prices, cached metadata and 7-day price observations | API route and source policy | Implemented in repo; current live endpoint not checked |
| KrishiShare | Machinery listings, structured service terms, bookings, overlap guard and evidence | Migrations and docs | Implemented in SQL/code; real-provider acceptance unverified |
| FarmLoop | By-product listings, processor acceptance, moisture/contamination disclosures and quality checks | Migrations and docs | Implemented in repo; lab quality not certified |
| KrishiTransit | Vehicle/capacity/route, accepted job, pickup-to-delivery states and private evidence | Migrations and docs | Implemented in repo; no real transport job verified |
| FPO | Member register and aggregate produce lots with immutable member contribution snapshots | Atomic aggregate RPC and constraints | Implemented in SQL; live two-account test not rerun |
| Municipality | Source-linked contacts, district-scoped enquiries, verified role responses and event history | Directory and RLS migrations | Implemented in repo; contact/service availability needs revalidation |
| Moderation/trust | Reports, disputes, listing moderation, audit/events | Migrations and docs | Implemented in repo; operational staffing unknown |
| Storage Guardian | ESP32 DHT22/DS18B20 telemetry, rain/water/pest events, local alert and advisory score | Firmware, Edge Function and simulator | Simulation and build paths documented; physical field validation not established |
| Authentication/consent | Magic-link identity, profile completeness and versioned policy consent | Auth code and migrations | Implemented in repo; real email delivery not tested |
| Payment/settlement | Actual money movement | Explicit product non-goal | Not implemented |
| AI/ML decisions | AI buyer matching/crop prediction | Explicit product non-goal | Not implemented |

## Critical semantic distinctions

Reference mandi price is not an offer. Asking price is not buyer acceptance. Accepted offer is not payment. Participant-reported completion is not independent proof of settlement. Municipality enquiry is not municipal pickup booking. Quality entry is not laboratory accreditation. Simulator telemetry is not physical sensor telemetry.