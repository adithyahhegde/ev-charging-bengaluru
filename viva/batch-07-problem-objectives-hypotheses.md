# Batch 7 — Problem statement, measurable objectives and hypotheses

**Research cut-off:** 16 December 2026  
**Status:** Batch design completed. The locked ISA baseline is reproduced as the controlling statement; no change is proposed to its title, question, objectives or scope.  
**Evidence status:** This deliverable operationalises the research. It does not report empirical corridor results because the BEE raw inventory and routable Karnataka road-network extract have not yet been inspected.

## 1. Controlling ISA baseline (unchanged)

**Title:** Are Karnataka's Highways Ready for Electric Cars?  
**Subtitle:** Assessing public charging availability and route coverage on selected corridors.

**Central research question:**

> To what extent do public fast-charging facilities provide accessible route coverage and point-in-time availability for passenger electric cars on selected Karnataka highway sections, and where should improvements be prioritised?

**Problem statement (ISA wording retained):**

For intercity electric-car travel, drivers need public fast-charging facilities that are suitably spaced, compatible with their vehicles, accessible from the highway and available when required. A station appearing in an inventory does not by itself prove that it has been commissioned, that its connector is suitable for a passenger car, or that it is available when a driver reaches the location.

The Ministry of Heavy Industries reported 236 Oil Marketing Company charging-station records across four Bengaluru-linked highway corridors in December 2025, with 149 recorded as installed and 87 as commissioned. The same response stated that no specific study to determine the adequacy of charging infrastructure on those routes had been conducted at that time. These figures cover the named OMCs, not every public or private charging operator.

The Comptroller and Auditor General's FAME performance audit (Report No. 10 of 2026) documents why implementation status needs to be checked rather than assumed. Joint inspections of 104 charging stations/chargers during February–July 2023 found issues such as equipment not powered, removed, damaged or not properly understood by site personnel. The audit also found that the EV Yatra app did not show real-time status during the period examined. The Ministry subsequently reported revised September 2024 guidelines with non-confidential open-API provisions and OMC onboarding by February 2025. This is a historical audit finding and a subsequent policy response; the current completeness and researcher accessibility of live status data still need to be tested.

Karnataka's Clean Mobility Policy 2025–30 states that fast-charging or battery-swapping infrastructure will be provided every 50 km on highways between prominent cities. This is a policy intention, not evidence that the spacing has been achieved. Therefore, an evidence-based assessment is required to reconcile charging-location records, distinguish installation and commissioning status from current availability, measure actual road-network coverage and identify underserved highway stretches.

## 2. Scope and delimitations

- **Geography:** Candidate Karnataka sections of NH-48 (Bengaluru–Pune), NH-44 (Bengaluru–Hyderabad), NH-275 (Bengaluru–Mysuru) and Bengaluru–Chennai Expressway. Final sample is selected only after route, station, completeness and comparability screening.
- **Vehicle:** Passenger electric cars.
- **Infrastructure:** Publicly accessible DC fast-charging opportunities compatible with selected passenger-car models/connectors. Home charging, private depots, battery swapping and freight charging are outside the core study.
- **Decision:** Identify underserved route stretches and screen candidate zones by marginal improvement in coverage/accessibility. A screened zone is not a sanctioned or engineering-approved site.
- **Time:** Source snapshots and observations retain their actual reference dates. The analysis must not pretend that records from different dates are simultaneous.
- **Excluded claims:** No EV demand forecast, utilisation, uptime, queue, waiting-time, revenue, profitability, grid-capacity or transformer-loading claim without the relevant data.

## 3. Four measurable objectives — baseline wording preserved

| Objective | Measurable operational tasks | Core variables / evidence | Method | Output |
|---|---|---|---|---|
| 1. Develop a reconciled inventory of public passenger-car fast-charging locations on the selected Karnataka highway sections by combining the BEE public charging inventory with corridor-specific government records, while removing duplicates and retaining source provenance. | Parse source rows; standardise names/operators/addresses; validate coordinates; identify duplicates/conflicts; classify connector, DC power and public-access evidence; record missing fields. | Source ID, snapshot date, operator, site/station/EVSE/connector identifiers, coordinates, connector, power, access, provenance and match confidence. | Source-schema comparison; deterministic and review-based record linkage; coordinate and attribute QA. | Reconciled inventory, duplicate/conflict log, inclusion/exclusion register and source-lineage table. |
| 2. Assess implementation and availability status by distinguishing listed, installed, commissioned, app-reported available/unavailable and field-verified status, with timestamps wherever observed. | Preserve each status as a separate field; count records by source/status/date; log app or field observations with timestamp and observation method; report unknowns. | Listed status; installed/commissioned source status; app status and timestamp; field result and timestamp; status source and coverage. | Descriptive cross-tabulation and point-in-time verification. Compare statuses only when site identity and observation dates are compatible. | Status-evidence table and point-in-time verification summary. No long-run uptime inference. |
| 3. Measure route coverage and charging gaps using road-network distances, charger compatibility and transparent usable-range scenarios for selected passenger electric cars, while comparing the result with Karnataka's 50 km policy benchmark. | Build directed Karnataka route geometry; validate legal access and station snapping; assign chainage; compute successive compatible charging gaps; test model-specific lower/base/higher usable-range scenarios. | Route length, direction, site access detour, chainage, connector compatibility, DC power, vehicle model, OEM range/test cycle, scenario reserve assumption and gap distance. | Directed road-network GIS; network-distance/chainage calculations; scenario and sensitivity analysis; separate 50 km policy comparison. | Corridor maps, gap distribution, scenario coverage tables and policy-benchmark comparison. |
| 4. Identify and prioritise underserved highway stretches and candidate locations based primarily on the improvement in route coverage and only those additional site criteria supported by reliable data. | Generate candidate zones only from evidenced public roadside locations; estimate each candidate's marginal change in maximum gap and range-infeasible intervals; record access and other verified criteria. | Candidate coordinates/source, existing gap, added coverage, access detour, directionality, public-access evidence and documented site attributes. | Transparent marginal-coverage screening and lexicographic ranking; sensitivity across range scenarios. | Prioritised candidate-zone shortlist with evidence, limitations and follow-up feasibility needs. |

## 4. Research propositions and testable hypotheses

This is a primarily descriptive, spatial case study. Hypotheses are useful only where a valid observation unit and denominator exist. They must not force inferential statistics onto an incomplete inventory. The following are **pre-specified, conditional hypotheses**, not findings.

### H1 — Policy-spacing coverage
- **H1a (descriptive proposition):** At least one validated selected corridor contains a consecutive eligible-charger gap greater than 50 road-network km.
- **Null for a formal corridor-level test:** No eligible consecutive gap on the analysed corridor exceeds 50 km.
- **Measure:** Maximum and full distribution of along-route gaps between eligible, accessible, compatible public fast-charging opportunities.
- **Decision rule:** Compare each directed corridor's observed gaps with 50 km. Report exact gap distances and uncertainty; do not infer statewide policy failure from a selected sample.
- **Dependency:** Validated route geometry, geocoded eligible sites and legal access.

### H2 — Vehicle-range sensitivity
- **H2 (scenario proposition):** The proportion of route intervals that exceed usable vehicle range differs across the pre-defined lower, base and higher range scenarios.
- **Measure:** Count and total length of intervals exceeding each scenario range; report by corridor and vehicle model.
- **Decision rule:** Report scenario differences, not a population-level statistical significance claim unless a defensible sampling/inferential design is later established.
- **Dependency:** OEM-verified model/connector specifications and documented, pre-set usable-range assumptions.

### H3 — Marginal benefit of candidate locations
- **H3 (screening proposition):** Adding at least one eligible candidate zone to a corridor's existing network reduces its maximum range-infeasible gap under at least one pre-defined vehicle-range scenario.
- **Measure:** Change in maximum uncovered gap and number/length of range-infeasible intervals before versus after adding each candidate.
- **Decision rule:** Rank candidates by marginal coverage gain; report access constraints separately. A positive modelled gain does not prove land, grid, planning or commercial feasibility.
- **Dependency:** Existing validated network plus evidence-backed candidate coordinates and access paths.

### H4 — Difference between recorded implementation and point-in-time availability
- **H4 (conditional status proposition):** Among sites that can be reliably matched across sources and checked at a timestamp, app-reported or field-observed availability is not identical to the historical installed/commissioned classification.
- **Measure:** Matched-site status cross-tabulation with observation date/time, source and denominator.
- **Decision rule:** Describe discordant records and missingness. Do not calculate a general failure rate unless the checked sample is representative and its selection process is defensible.
- **Dependency:** Researcher-accessible current status or a documented spot-check sample. If unavailable, H4 is not tested; status evidence remains source-level only.

### Hypothesis handling rule
H1–H3 are spatial/scenario propositions and should normally be reported with descriptive measures and sensitivity analysis. H4 is conditional on status observations. Do not invent p-values, confidence intervals or significance claims from a purposive set of corridors or an incomplete inventory. If a faculty member requires formal null-hypothesis testing, first define a defensible sampling frame, unit, sample size and inferential population.

## 5. Conceptual logic

**Evidence inputs → validation → accessibility measurement → scenario assessment → prioritisation**

1. Inventory evidence establishes what locations are recorded.
2. Status evidence distinguishes reported implementation from a dated availability observation.
3. Network geometry and compatibility determine which locations are usable charging opportunities for the selected passenger cars.
4. Road-distance gaps are assessed against model-specific usable-range scenarios and, separately, the Karnataka 50 km policy benchmark.
5. Candidate zones are compared by their marginal contribution to coverage, subject to documented access evidence.

This is a coverage/accessibility framework, not a causal model. It does not establish that charging stations cause EV adoption or that the candidate with the largest coverage gain will have the highest commercial demand.

## 6. Significance

### Academic significance
Applies established facility-location and range-coverage concepts to a geographically bounded Indian highway case, with explicit source reconciliation and status-evidence distinctions. The contribution is empirical and contextual, not a claim of a new algorithm.

### Managerial and policy significance
Can help state agencies, highway planners and charging operators identify route stretches where the documented public fast-charging network provides weaker spatial access, and identify candidate zones for further feasibility work.

### User significance
Separates a charger shown in a directory from a compatible, accessible charging opportunity with a dated status observation. This makes the limits of information available to intercity EV drivers visible.

## 7. Objective-to-rubric alignment

| Viva criterion | Evidence to present | Marks |
|---|---|---:|
| Problem statement | Intercity access problem; MHI OMC-specific status distinction; CAG historical audit context; Karnataka policy intention; bounded empirical question | 5 |
| Objectives | Four sequential, measurable objectives with variables, methods and outputs | 5 |
| Literature and gap | International range/location models; Indian GIS/siting studies; freight-government precedents; carefully qualified provisional gap | 5 |
| Research design and methods | Applied spatial case study; BEE-primary/MHI supplement; OSM road network; status evidence; range scenarios; candidate screening; conditional traffic extension | 5 |
| **Total** | | **20** |

## 8. Feasibility and decision gates

| Gate | Required evidence | If it fails |
|---|---|---|
| Inventory validity | BEE raw file parsed; fields, dates, coordinates, missingness and duplicates documented | Narrow claims to a clearly bounded source subset or defer corridor; do not call OMC records the complete market |
| Corridor validity | Karnataka-only route alignment and connected routable geometry | Exclude unresolved route sections or corridor; document exclusion |
| Charger eligibility | Public access, DC fast-charge and passenger-car connector evidence | Keep unknowns separate; exclude from primary eligible count and show sensitivity |
| Status verification | Timestamped API/app/field observations with matched station identity | Report only historical source categories; do not claim present availability or uptime |
| Range scenarios | Selected OEM model/variant and connector; documented usable-range assumptions | Keep range results as sensitivity assumptions; do not imply measured highway performance |
| Candidate zones | Mapped location and credible access evidence | Report as conceptual gap zones, not recommended build sites |
| Traffic extension | Comparable classified counts matched by location, direction, period and vehicle class; EV share/OD evidence for demand claims | Omit traffic weighting; retain core spatial analysis |

## 9. Limitations to disclose

- Candidate corridors are not a random or final sample; selection depends on raw data and route comparability.
- BEE inventory snapshot is dated 26 October 2025; MHI corridor annexure is OMC-specific and dated 2 December 2025. They are not simultaneous or interchangeable.
- Installed and commissioned are historical source classifications, not live availability.
- Point-in-time app/field status does not establish uptime or long-term reliability.
- OSM geometry requires validation; route relation labels and nearest-point snapping do not prove legal access.
- OEM test-cycle range is not guaranteed highway usable range.
- 50 km is a Karnataka policy intention/benchmark, not a universal technical threshold.
- Traffic counts alone are not EV charging demand; route-level EV share/OD evidence is required for a demand claim.
- Candidate coverage gains do not establish land availability, grid capacity, cost, revenue or commercial feasibility.

## 10. References and evidence basis

The controlling baseline and analytical definitions are in:
- `viva/isa-baseline.md` (locked; unchanged).
- `methodology/batch-06-analytical-design-feasibility.md`.
- `literature/batch-05-literature-and-gap-audit.md`.

Key primary sources:
1. Ministry of Heavy Industries / PIB. (2 December 2025). Lok Sabha answer and OMC corridor annexure, PRID 2197548. https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548
2. Comptroller and Auditor General of India. (2026). Report No. 10 of 2026, Performance Audit of FAME India Scheme. https://d1jmc0u14z2tmp.cloudfront.net/uploads/download_audit_report/2026/CAG-Report-no.-10-of-2026-English-06a7d48d05c4f65.94316820.pdf
3. Government of Karnataka. (2025). Karnataka Clean Mobility Policy 2025–30, §4.3.1. https://www.nitiforstates.gov.in/public-assets/Policy/policy_files/Karnataka%20Clean%20Mobility%20Policy%2C%202025-30.pdf
4. Ministry of Power. (17 September 2024). Guidelines for Installation and Operation of Electric Vehicle Charging Infrastructure–2024. https://www.powermin.gov.in/static/uploads/2025/07/0778e46ab2a12de26bf3d9f2239db9c1.pdf
5. Bureau of Energy Efficiency. (10 June 2024). EV Yatra PMU procurement specification, GeM Bid GEM/2024/B/5033458. https://beeindia.gov.in/en/file/7313/download

**Access date for current official source-page checks:** 16 December 2026.

## 11. Batch 7 completion statement

The problem statement, title, central question, four objectives and candidate corridor scope remain exactly as locked in the ISA baseline. This batch operationalises the objectives and defines conditional hypotheses, significance, delimitations and feasibility gates. No empirical hypothesis is declared supported or rejected. Batch 7 is complete as a research-design deliverable; raw-file and GIS validation remain outstanding under Batches 1 and 2 and must precede final corridor selection or numerical findings.
