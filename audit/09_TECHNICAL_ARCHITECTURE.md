# Technical Architecture — KRISHI CONNECT 360

## Current architecture (source/docs-derived)

```mermaid
flowchart TD
  Participant[Farmer / buyer / provider / FPO / municipality] --> WEB[Next.js App Router on Vercel]
  WEB --> AUTH[Supabase Auth]
  WEB --> PG[(Supabase PostgreSQL + RLS + triggers)]
  WEB --> STORE[Private Supabase Storage]
  WEB --> MANDI[Cached AGMARKNET server proxy]
  ESP[ESP32 + DHT22 + DS18B20] --> EDGE[Storage Guardian Edge Function]
  EDGE --> PG
  SIM[Wokwi / browser simulator] --> EDGE
  PG --> EVENTS[Offers, bookings, jobs, enquiries, audit events]
  PG --> IMPACT[Participant-reported outcome measures]
```

## Assessment

- A Next.js modular monolith with Supabase is appropriate for early pilot; do not split into services before load or team structure justifies it.
- Postgres is used as the transaction state authority: row locking, triggers, check constraints and RLS enforce roles, quantities, overlap, state transitions and district/participant boundaries.
- The AGMARKNET feed is separate from buyer offers and is cached to limit upstream requests.
- Storage Guardian telemetry is separate from commercial transactions; simulated data is source-labelled.
- The Edge Function uses service-role credentials only server-side and authenticates a user JWT/device key in the function because the function is deployed with verify_jwt=false.
- Domain complexity and support workflows, not software scale, are the near-term architecture bottleneck.

## Recommended product architecture

Keep one canonical transaction data model. Use an explicit, measured first-wedge flow—e.g. produce offer comparison in one taluk—before activating machinery, waste, transport, FPO and municipal modules simultaneously. Add payment only with a separate ledger and reconciled settlement workflow. Keep sensor data, quality records and economic transactions as distinct evidence domains.