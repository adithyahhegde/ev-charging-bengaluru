# Beyond Installation: EV Charger Availability on Karnataka Highways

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
The working scope is selected major highway corridors within Karnataka. The preferred plain-language title is “Beyond Installation: Are EV Chargers Available on Karnataka's Highways?” Four Bengaluru-linked corridors are candidates, not a fixed final sample. A new status audit found OMC aggregate operationalised counts and corridor-level installed/commissioned records, but no verified site-level historical uptime dataset. See batches/operational-status-data-audit.md. The final sample depends on raw-file validation and the ability to verify point-in-time status.
