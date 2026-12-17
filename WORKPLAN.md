# Workplan: Complete research batches

The research agent must complete exactly one substantial, self-contained batch per run. Do not split completed work into tiny updates or repeat a completed batch. Read this file and the batch log first. Select the earliest unchecked batch, complete its acceptance criteria, save results and commit. If a source is inaccessible, record the attempt and blocker, classify the gap, and finish using verifiable alternatives. Never invent access or data.

## Batch 1 — Core dataset acquisition and inspection
- [x] Verify official/public charging inventory source and date/format.
- [x] Verify Karnataka EV registration source and actual geographic granularity.
- [x] Verify CEA and BESCOM EV electricity-consumption sources.
- [x] Inspect available source-page metadata/schema and document download blockers.
- [x] Produce data dictionary, quality/feasibility report and reproducible acquisition instructions.
- [x] Inspect the actual BEE PDF at row level for the Karnataka section and the MHI/Lok Sabha corridor annexure (missingness, duplicates, coordinates, status, extraction provenance and exact section pages). VAHAN/CEA/BESCOM remain catalogue-level only; see `batches/batch-01-acquisition-validation.md`.
- Deliverables: `batches/batch-01-core-datasets-audit.md`, `batches/batch-01-acquisition-validation.md`, `data_dictionary/batch-01-core-dataset-dictionary.md`.

## Batch 2 — Spatial and contextual datasets
- [x] Identify OSM/Geofabrik road-network acquisition routes and ODbL obligations.
- [x] Identify WorldPop 2025 100m population raster metadata (optional contextual layer).
- [x] Identify GBA ward boundary metadata (no longer part of the core highway study).
- [ ] Identify/validate the selected National Highway and expressway segments within Karnataka.
- [ ] Obtain and validate raw road network and spatial charger data; check coordinate reference systems, network continuity and station-to-route snapping.
- [ ] Add roadside amenities/settlements or land-use layers only when they are needed for candidate-site screening and the source is compatible.
- Deliverable: batches/batch-02-spatial-contextual-data.md; corridor GIS validation remains outstanding.

## Batch 3 — EV charging system operations and data model
- [x] Explain site/station/EVSE/connector/session/CPO/CSMS/eMSP/utility entities and operational flow.
- [x] Review OCPP 1.6 and 2.0.1 transaction, meter, status, monitoring and device-model capabilities.
- [x] Review OCPI modules and current version status; distinguish CPO–CSMS from CPO–eMSP exchanges.
- [x] Verify relevant clauses in the final Ministry of Power 17 Sep 2024 guidelines, including BEE/CNA, public information, APIs and annual energy sold per EV charger.
- [x] Map session, meter, status, fault/maintenance, tariff, grid and financial fields to likely system of record.
- [x] Define metrics and minimum fields, privacy controls and public-data vs permission-only classification.
- Deliverables: batches/batch-03-charging-operations-data-model.md, data_dictionary/batch-03-operational-data-field-matrix.md.

## Batch 4 — Operational data-access feasibility
- Verify point-level status and current availability access through EV Yatra/BEE and participating CPO apps/APIs; determine whether snapshots can be exported with timestamps.
- Distinguish the MHI state-level OMC installed/operationalised counts (1 Mar 2026) from point-level corridor records (2 Dec 2025); no site-level uptime dataset is currently verified.
- Investigate OCPP/OCPI status, session, meter and fault records only as an optional operator-data request; technical capability is not proof of access.
- Verify BEE/CNA inventory access, corridor-wise OMC annexures and relevant Karnataka policy sources.
- Investigate IHMCL/NHAI ATCC or toll-plaza traffic-count access for selected corridor segments; treat access as uncertain until a downloadable file or formal public release is verified.
- Prepare precise, unsent requests only where the missing field is material; define a spot-check fallback if live status cannot be exported.
- Do not call a one-time available/unavailable observation “uptime” or “reliability”.

## Batch 4 deliverable
- `batches/batch-04-operational-data-access-feasibility.md` — source-by-source status evidence, CAG audit findings, unsent data request, feasibility matrix and public-data fallback.

## Batch 5 — Academic literature and research-gap audit
- Review peer-reviewed work on highway/intercity EV charging coverage, range anxiety, corridor accessibility, fast-charging location-allocation, traffic-weighted siting and Indian highway charging policy, prioritising Karnataka and comparable corridors.
- Compare methods, geography, periods, datasets, findings and limitations.
- Produce annotated bibliography and evidence-backed gap assessment; do not claim novelty without evidence.

## Batch 6 — Analytical design and feasibility
- [x] Specify units, eligibility rules and source-to-variable-to-method-to-output mapping.
- [x] Define BEE-primary / MHI-OMC-supplement integration, source lineage, duplicate matching and conflict handling.
- [x] Define corridor screening gates; final sample remains conditional on raw route and station validation.
- [x] Specify directed OSM/official road-network workflow, station access, snapping, map-matching, chainage and gap metrics.
- [x] Define vehicle-model compatibility and lower/base/higher usable-range scenario protocol without inventing final values.
- [x] Define policy benchmark comparison and transparent candidate-zone marginal coverage screening.
- [x] Compare core spatial model with conditional traffic-weighted extension and identify the additional EV-share/OD evidence needed for a demand claim.
- [x] Document feasibility gates, limitations, data fallbacks and implementation sequence.
- [ ] Execute raw-file route alignment, network topology and station snapping validation — deferred to outstanding Batch 1/2 raw-data validation; no raw files inspected in this batch.
- Deliverable: methodology/batch-06-analytical-design-feasibility.md.

## Batch 7 — Problem statement, objectives and hypotheses
- [x] Preserve the locked ISA problem statement, title, central question, objectives and candidate scope.
- [x] Operationalise all four objectives with variables, methods and outputs.
- [x] Define conditional, measurable hypotheses/propositions and rules against unsupported inference.
- [x] Explain significance, delimitations and evidence-dependent feasibility gates.
- [x] Align the deliverable to all four viva rubric components.
- Deliverable: viva/batch-07-problem-objectives-hypotheses.md.

## Batch 8 — Viva-ready research design package
- [x] Assemble title, problem statement, objectives, gap, conceptual framework, methodology, datasets, analyses, limitations, contribution and references.
- [x] Produce six-slide outline and likely faculty cross-questions.
- [x] Audit every objective against data, method and output.
- [x] Preserve ISA baseline and explicitly separate design completion from outstanding empirical validation.
- Deliverable: `viva/batch-08-viva-ready-research-package.md`.

## Data integration protocol
- Choose one primary source per variable wherever possible.
- Add a secondary source only to cross-check or fill a specific missing field; do not append overlapping station inventories without record-level reconciliation.
- Before joining, compare publisher definition, snapshot date, geography, unit of observation, coordinate quality, identifiers and licence.
- Keep source lineage for every final station record; retain conflicting values rather than silently overwriting them.
- Use RTO registrations only as contextual adoption evidence unless route-level travel data are actually present.
- Traffic counts are required only for a traffic-weighted demand/siting claim. Without compatible traffic data, describe the model as spatial coverage/accessibility-based.
- Do not estimate charger utilisation, charging sessions, waiting time or profitability from station locations, traffic counts or EV registrations.

## ISA baseline lock
- Approved ISA title: **Are Karnataka's Highways Ready for Electric Cars?**
- Subtitle: *Assessing public charging availability and route coverage on selected corridors.*
- Approved scope: passenger-car public fast-charging access on candidate Karnataka sections of NH-48, NH-44, NH-275 and Bengaluru–Chennai Expressway, subject to raw-data corridor screening.
- Approved ISA central question, problem statement, objectives, literature gap, design, data sources and techniques are documented in `viva/isa-baseline.md`.
- The ISA baseline is final for the current presentation. Continue the remaining data validation, literature, access and analytical tasks. Do not silently rewrite the ISA title, question, objectives or core scope. If new evidence requires a material revision, document a separate proposed amendment and explain the evidence; do not alter `viva/isa-baseline.md` without the user's instruction.

## Completion log

- [x] Batch 1 raw-file inspection — BEE Karnataka extract (8,228 table rows) and MHI corridor annexure (236 rows) inspected on 17 Dec 2026. Source licence and public-repository mirroring caveats are recorded in `data/README.md`.

- [x] Batch 5 — Targeted literature and research-gap audit completed; see `literature/batch-05-literature-and-gap-audit.md`. This is not yet a PRISMA-compliant systematic review; full database exports, citation chaining and remaining full-text checks are final-paper QA tasks.
- [x] Batch 1 — Core charging-inventory raw inspection completed for the uploaded BEE Karnataka subset and MHI corridor annexure; VAHAN/CEA/BESCOM remain catalogue-only. GIS validation remains in Batch 2.
- [x] Batch 2 — Spatial/contextual data (source and metadata feasibility completed; raw GIS validation outstanding)
- [x] Batch 3 — Charging operations data model
- [x] Batch 4 — Data access feasibility (public source audit, operational-status limitations, permission-based data fields and fallback design completed; no operator feed obtained)
- [x] Batch 5 — Literature and gap (targeted audit complete; final-paper systematic search QA remains)
- [x] Batch 6 — Analytical design and feasibility specification complete; no raw spatial analysis claimed. See methodology/batch-06-analytical-design-feasibility.md.
- [x] Batch 7 — Problem, objectives and hypotheses completed; see viva/batch-07-problem-objectives-hypotheses.md.
- [x] Batch 8 — Viva-ready research design package assembled; raw BEE/OSM validation and full systematic-literature QA remain open gates. See `viva/batch-08-viva-ready-research-package.md`.

## Rules
- Use current web research for changing facts; cite canonical URLs, publisher, dates and access dates.
- Prefer official portals, standards and peer-reviewed literature.
- Do not commit large raw files, restricted data, PII, credentials or secrets.
- Never claim station utilisation, historical uptime/reliability, queues, revenue, profitability, feeder capacity or transformer loading without corresponding records. A state-level OMC operationalised count does not provide station-level status.
- Treat RTO registrations as RTO-level, not ward-level.
- Do not open PRs, contact organisations, submit forms or incur costs.
- Commit only to `main` in adithyahhegde/ev-charging-bengaluru. This is now the dedicated project repository.
