# Are Karnataka's Highways Ready for Electric Cars?

## Purpose
Dedicated research workspace for the user's MBA case study on whether public EV fast-charging stations listed along selected Karnataka highway corridors are commissioned, reported available and accessible to drivers. This repository is separate from the previous NYC taxi capacity-planning research.

## Provisional research direction
Assess reported installation/commissioning status, seek timestamped current-availability evidence where accessible, measure road-network charging coverage along selected Karnataka highway corridors, identify underserved stretches and screen priority locations for additional facilities. Candidate corridors include Karnataka sections of Bengaluru–Pune (NH-48), Bengaluru–Hyderabad (NH-44), Bengaluru–Mysuru (NH-275) and Bengaluru–Chennai Expressway, subject to data completeness and route relevance. This is not a statewide urban charging study.

The ISA baseline is fixed in `viva/isa-baseline.md`. Further research may refine evidence and data feasibility, but the agent must not silently change the ISA title, central question, objectives or core scope.

## Research principles
1. Start from a real, evidenced problem, not an algorithm.
2. Separate observed data from estimates, proxies and assumptions.
3. Distinguish listed, installed, commissioned/operationalised, app-reported available and field-verified status. Do not equate them. Do not claim uptime, reliability over time, utilisation, queueing, revenue, profitability or grid capacity without corresponding repeated status/session/utility records.
4. Treat EV registrations by RTO as RTO-level context only; do not use them as direct corridor traffic or route demand.
5. Restrict the main spatial analysis to selected highway segments inside Karnataka; do not analyse entire interstate routes unless the research explicitly requires a cross-state comparison.
6. Combine datasets only when their definitions, time periods, geographic units and identifiers are compatible. Use secondary datasets to fill specific missing fields or cross-check records, not to force joins.
7. Use road-network distance rather than straight-line distance for corridor accessibility. Preserve separate fields for site, station, EVSE and connector.
6. Prefer primary government sources and peer-reviewed literature; use commercial/third-party datasets for cross-checking only.
7. Record exact dataset version, extraction date, time range, geography, variables, file format, licence, limitations and reproducible acquisition steps.
8. Do not upload personal data, API keys, credentials or non-public operator records to this repository.

## Assessment context
The viva evaluates:
- Research content: problem statement (5 marks) and objectives (5 marks).
- Research design and methodology: literature review/research gap (5 marks) and methodological appropriateness, data sources and analytical techniques (5 marks).

## Workspace structure
- `WORKPLAN.md`: batch-based research plan and completion criteria.
- `SOURCE_REGISTER.md`: known source leads and verification status.
- `batches/`: complete, self-contained outputs from each research batch.
- `data_dictionary/`: inspected schemas and variable definitions.
- `methodology/`: analytical design, operational definitions and validation plan.
- `literature/`: literature map, synthesis and research-gap assessment.
- `viva/`: problem statement, objectives, methodology and presentation outline.

## Current status
The ISA working title is **Are Karnataka's Highways Ready for Electric Cars?** The subtitle is *Assessing public charging availability and route coverage on selected corridors.* The scope is passenger-car public fast charging on candidate Karnataka sections of NH-48, NH-44, NH-275 and Bengaluru–Chennai Expressway. Final corridor selection depends on raw-file validation. The ISA baseline is fixed in `viva/isa-baseline.md`; the agent continues the remaining research tasks.


## Raw charging-inventory acquisition update (17 December 2026)
The user supplied the BEE EV Public Charging Stations PDF and the MHI/Lok Sabha corridor annexure. Both were parsed and row-level quality-checked. The BEE Karnataka section yielded 8,228 table records; the MHI annexure yielded 236 corridor-wide OMC records. See `batches/batch-01-acquisition-validation.md`, `data/README.md` and `SOURCE_REGISTER.md` for hashes, schema, anomalies and limits. The ISA baseline is unchanged. The raw road network, route snapping and final corridor subset are still pending.

The public GitHub repository does not mirror the original PDFs or row-level extracts in this run because source-specific reuse licensing was not explicit and the connected GitHub write interface does not support binary PDF uploads. Official source links and provenance are recorded in `data/README.md`.
