# Privacy and Compliance — KRISHI CONNECT 360

## Data classes

Participant name, phone/email, district/taluk/village and organisation; optional locality/geolocation; produce listings and offer details; machinery/transport routes; private evidence/photos; municipal enquiry history; FPO member quantities; device telemetry and device identifiers; consent versions.

## Privacy safeguards documented

- No Aadhaar, bank credentials, OTPs, land records or unrelated identity documents in MVP.
- Supabase Auth establishes channel control, not farmer status, land ownership or government eligibility.
- Participant type is self-declared; verification status requires platform administrator.
- Public provider coordinates are rounded to two decimal places in the documented design.
- Municipality records retain official source links and leave unpublished phone/email blank.
- Evidence storage is private and participant-scoped by intended policies.
- Storage Guardian uses per-device keys and source labels; no personal data is required by sensor payload itself.

## Gaps

- Formal retention schedule, account export/deletion, support contact and incident response remain release gates.
- Verify whether profile/location data are necessary for every user journey; avoid exact farm/home coordinates in public reads.
- Clarify municipality directory data controller/source and re-verification owner.
- Verify lawful basis and data-sharing/processor terms for FPO/municipality organisations.
- Legal counsel should review applicable Indian privacy requirements and any local-body data agreements before public launch.

This document does not certify DPDP compliance or government partnership.