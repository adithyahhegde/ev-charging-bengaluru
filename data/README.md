# Data acquisition and provenance

**Research workspace:** `adithyahhegde/ev-charging-bengaluru`  
**Updated:** 17 December 2026

## Source files inspected

| Dataset | Official source | Snapshot / publication | Uploaded PDF size | SHA-256 |
|---|---|---|---:|---|
| BEE public EV charging inventory | [BEE E-Mobility page](https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345) | Inventory labelled 26 Oct 2025 | 7,942,286 bytes | `f519218fa96a04f57b3c56e919a8045133e7df1307a77710cca0076ab25b6882` |
| MHI / Lok Sabha OMC corridor annexure | [Official 20-page PDF](https://sansad.in/getFile/lsapps/loksabhaquestions/annex/186/AU396_LRFGM0.pdf?source=lsapps) | Answered 2 Dec 2025, Question 396 | 565,673 bytes | `ecc81787807b8aec22272509e74833dc9790e15b34d544b708657facd7accab7` |

## Inspected data extracts (kept outside the public repository in this run)

- BEE Karnataka: 8,228 parsed table records from PDF pages 304–594, 12 source fields plus PDF-page provenance; no missing values; 1,825 exact repeated row copies; 10 coordinate plausibility anomalies. The records are rows, not unique stations.
- MHI corridor annexure: 236 location records from annexure pages 3–20; no missing coordinates/status values; 149 Installed and 87 Commissioned; six duplicate-review groups; corridor-wide and OMC-specific.
- Detailed findings and methods: [Batch 1 acquisition validation](../batches/batch-01-acquisition-validation.md).

## Why the row-level extracts and PDFs are not mirrored here

This is a public repository. The BEE page and parliamentary PDF did not display a source-specific reuse licence for these exact files during this review. The [Government Open Data Licence–India](https://data.gov.in/Godl) permits reuse of datasets offered under its terms, with attribution; an unqualified government-hosted PDF should not automatically be assumed to carry that licence.

Also, the connected GitHub writing tool available in this session supports UTF-8 text files and Git objects, not direct binary PDF upload. For these reasons, this repository records official links, provenance, checksums and aggregate QA results only. The original files and extracted CSVs remain available in the current conversation for the user's academic work. Do not mirror them publicly until reuse terms are confirmed and a binary-upload route is used.

## Data safeguards

- Preserve the BEE original row set and page provenance; do not silently remove duplicates or repair coordinates.
- Keep MHI raw corridor text and Installed/Commissioned status distinct; do not treat 236 OMC records as Karnataka-only or as a complete public/private inventory.
- Validate state boundaries, corridor alignment, coordinate snapping and charger compatibility before producing a final route coverage measure.
- Do not infer live availability, uptime, charging sessions, utilisation, waiting times, queueing or traffic demand from these PDFs.
