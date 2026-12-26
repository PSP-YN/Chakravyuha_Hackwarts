# Repository Profile — KRISHI CONNECT 360

**Audit snapshot:** 26 December 2026 (Asia/Kolkata)  
**Repository:** PSP-YN/Chakravyuha_Hackwarts (public, main)  
**Pre-audit source baseline:** 7 Dec 2026 commit series; summary commit at 26 Dec 2026.  
**Recursive tree:** 225 paths, not truncated.  
**Portfolio score:** 74/100 (relative opportunity prioritisation).

## Product identity

Karnataka-first agricultural coordination platform for farmers, buyers/traders, machinery owners, waste processors, transporters, municipalities and FPO/cooperatives. Optional Storage Guardian ESP32 hardware add-on monitors ambient and grain-core temperature with local alarms and a source-labelled advisory score.

## Stack and structure

- Next.js 15.5.29, React 19.1, TypeScript 5.9, Node 22.
- Supabase Auth, Postgres, RLS, private Storage and Edge Functions.
- Vercel, Mumbai region per repo docs.
- AGMARKNET server-side cached reference-price proxy.
- ESP32 Arduino/PlatformIO firmware and Wokwi/browser simulator.
- Root: `app/`, `components/`, `lib/`, `content/`, `public/`, `hardware/krishi-guard/`, `supabase/`, `tests/`, `docs/`, `scripts/`.

## Product modules

KrishiMarket 360; KrishiShare; FarmLoop; KrishiTransit; FPO workspace; municipality coordination; economic impact reporting; Storage Guardian.

## Product boundary

The repo is explicit that it is a coordination layer, not a guaranteed buyer, logistics operator, lender, insurer, government verification service, e-NAM replacement, payment processor or certified grain-safety service. Accepted offers are not proof of payment/settlement. Storage Guardian's condition index is a heuristic, not spoilage probability, moisture measurement or certification.

## Audit limitations

This is a targeted documentation, migration, Edge Function and firmware review. It does not exhaustively inspect all 225 paths, execute tests, query the deployed Supabase project, verify Vercel runtime, run live marketplace workflows or connect physical hardware.