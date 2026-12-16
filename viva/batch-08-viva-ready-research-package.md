# Batch 8 — Viva-ready research design package

**Prepared:** 16 December 2026  
**Status:** Viva package assembled. This is a research-design and presentation package, not an empirical results report. The ISA baseline in `viva/isa-baseline.md` is controlling and remains unchanged.

## 1. Title and scope

**Are Karnataka's Highways Ready for Electric Cars?**  
*Assessing public charging availability and route coverage on selected corridors.*

Study public passenger-car DC fast-charging access on candidate Karnataka sections of NH-48 (Bengaluru–Pune), NH-44 (Bengaluru–Hyderabad), NH-275 (Bengaluru–Mysuru) and Bengaluru–Chennai Expressway. These are screening candidates, not a fixed final sample. Select corridors only after validating route alignment, station coverage, data completeness and comparability.

Exclude home charging, private fleet depots, battery swapping and freight charging from the core study. The decision output is a defensible shortlist of underserved highway stretches and candidate charging zones that improve route coverage under transparent road-distance, connector-compatibility and passenger-car usable-range scenarios.

## 2. Problem statement

Intercity electric-car travel depends on public fast-charging facilities that are suitably located, accessible from the highway, compatible with the vehicle and available when needed. A station appearing in a directory does not establish that it has been installed, commissioned, is open to the public, has a compatible connector or is available at the time of travel.

The Ministry of Heavy Industries' 2 December 2025 response reported 236 Oil Marketing Company (OMC) charging-station records across four Bengaluru-linked corridors, with 149 in the Installed column and 87 in the Commissioned column. These are OMC-specific records, not a complete inventory of public and private operators. The response also stated that corridor-wise data were not centrally available and that no specific adequacy study had been carried out by the Government at that time.

The CAG's FAME performance audit (Report No. 10 of 2026) records historical implementation and information-system weaknesses, including chargers that could not be powered or were removed and a lack of real-time status in the EV Yatra database during the period examined. Its inspections were conducted in February–July 2023 on a selected national sample, so the findings cannot be extrapolated as a failure rate for the selected Karnataka corridors. The Ministry's later response on revised guidelines and OMC onboarding must also be recognised; present-day API availability, coverage and researcher access still require testing.

Karnataka's Clean Mobility Policy 2025–30 states an intention to provide fast-charging or battery-swapping infrastructure every 50 km on highways between prominent cities, naming Bengaluru–Pune and Bengaluru–Mysuru as examples. This is a policy benchmark, not evidence of delivery or a universal engineering/range requirement. An evidence-based assessment is therefore needed to reconcile station records, distinguish installation and commissioning from point-in-time availability, measure road-network coverage and identify underserved stretches.

## 3. Central research question

**To what extent do public fast-charging facilities provide accessible route coverage and point-in-time availability for passenger electric cars on selected Karnataka highway sections, and where should improvements be prioritised?**

## 4. Research objectives

1. Develop a reconciled inventory of public passenger-car fast-charging locations on selected Karnataka highway sections using the BEE public charging inventory and corridor-specific government records, removing duplicates and retaining source provenance.
2. Assess implementation and availability status by distinguishing listed, installed, commissioned, app-reported available/unavailable and field-verified status, with timestamps wherever observed.
3. Measure route coverage and charging gaps using road-network distances, charger compatibility and transparent usable-range scenarios for selected passenger electric cars, comparing results separately with Karnataka's 50 km policy benchmark.
4. Identify and prioritise underserved highway stretches and candidate locations based primarily on improvement in route coverage and only those additional site criteria supported by reliable data.

## 5. Literature review and provisional gap

Prior international research has established highway facility-location, range-coverage, charging-choice and range-anxiety models. Indian work includes urban charging-site planning and GIS/MCDM approaches. Government initiatives have examined freight-corridor charging, which is relevant context but differs from passenger-car charging access.

The potential contribution is an applied, reproducible empirical assessment for selected Karnataka highway sections that reconciles dated public and corridor-specific records, separates installation/commissioning from point-in-time availability, measures actual road-network access and tests passenger-car range scenarios.

**Gap wording for viva:** "Our preliminary review has not yet identified a current empirical assessment combining these elements for the selected Karnataka highway sections. The gap remains provisional pending full database searching, citation chaining and full-text review. We are not claiming this is the first study of EV charging placement or highway charging."

The literature audit is targeted, not PRISMA-compliant. It must not be described as a completed systematic review.

## 6. Conceptual framework

**Source records → data reconciliation and status evidence → directed road-network accessibility → vehicle-range scenarios → coverage-gap measurement → candidate-location screening.**

- Inventory records establish which sites are documented.
- Status evidence distinguishes recorded implementation from a dated availability observation.
- Road geometry, public access and connector compatibility establish which locations are usable opportunities for the selected passenger cars.
- Road-network gaps are compared with vehicle-specific usable-range scenarios and, separately, the 50 km policy benchmark.
- Candidate zones are compared by their marginal improvement in route coverage.

This is a descriptive spatial framework, not a causal model. It does not establish EV adoption effects or commercial demand.

## 7. Research design and methods

### Design
Applied, descriptive, spatial case study using secondary government inventory and road-network data, supplemented by timestamped app/API/field observations if accessible.

### Units of analysis
Charging site; station; EVSE; connector; directed highway segment; candidate charging zone. These units must not be conflated.

### Source-to-variable-to-method map

| Variable / evidence | Primary source | Supplement only when needed | Method | Output |
|---|---|---|---|---|
| Public charger location and attributes | BEE public charging inventory (snapshot labelled 26 Oct 2025) | MHI/PIB OMC corridor annexure for cross-check or a specific missing OMC record | Parse, standardise, coordinate QA, deduplicate with lineage | Reconciled inventory |
| Installed / commissioned status | MHI/PIB corridor annexure, 2 Dec 2025 | Operator/field evidence for specific records | Preserve original status and reference date; descriptive cross-tabulation | Status evidence table |
| Point-in-time status | Current EV Yatra/CPO API or timestamped app/field observation, only if accessible | No inferred substitute | Record timestamp, source, station/EVSE identity and observation method | Spot-check status summary |
| Road geometry and access | OSM/Geofabrik routable road network | Validated official alignment/chainage if available | Directed graph, route continuity, access path and snapping QA | Karnataka route network |
| Vehicle compatibility and range | OEM specifications for selected passenger-car models | Technical standards or comparable independent tests | Match connector/power; define lower/base/higher usable-range scenarios | Model-specific scenario inputs |
| Policy benchmark | Karnataka Clean Mobility Policy 2025–30, §4.3.1 | Official implementation updates | Compare observed gaps separately with the policy's 50 km intention | Policy comparison |
| Traffic counts (conditional) | IHMCL/NHAI classified counts, only if a usable file is obtained | Compatible official toll-plaza counts | Match location, direction, period and vehicle class before weighting | Optional traffic-exposure extension |
| EV share / OD trips (required for EV demand claim) | Direct route-level evidence, if available | None inferred from RTO registrations | Use only if direct and temporally/geographically aligned | Currently unavailable; no demand forecast |

### Core analytical workflow
1. Acquire and freeze file versions, dates, licences and checksums.
2. Inspect schemas and raw rows; validate missingness, duplicates, coordinate ranges, CRS, identifiers and category definitions.
3. Reconcile BEE and MHI records without appending overlapping inventories blindly. Preserve original fields, source row IDs, conflicts and match confidence.
4. Trace the Karnataka-only directed highway segments and test road class, connectivity, directionality, interchanges, service roads and route continuity.
5. Snap stations through a documented access-path method; do not assume the nearest road is the correct carriageway or legal entrance.
6. Calculate along-route chainage and successive compatible charger gaps.
7. Select representative passenger-car models from verified OEM specifications. State test cycle, connector and DC charging compatibility. Define lower/base/higher usable-range assumptions explicitly; do not treat certified range as guaranteed highway range.
8. Identify route intervals that exceed each scenario's usable range.
9. Screen candidate zones by marginal reduction in maximum gap / range-infeasible intervals. Present access and other verified constraints separately.
10. Run sensitivity checks for corridor inclusion, range assumptions, access tolerance and source-date mismatch.

### Corridor selection gates
Retain a candidate corridor only if a reproducible Karnataka-only route can be traced; the network is sufficiently connected; charging records have usable location/eligibility fields; the source definitions and dates can be reconciled; and the resulting sample supports a meaningful, reproducible assessment. Do not select a route simply because OMC counts appear low.

## 8. Hypotheses / propositions

These are conditional, pre-specified propositions, not findings.

- **H1 (policy-spacing proposition):** At least one validated corridor contains a consecutive eligible-charger gap greater than 50 road-network km. Report observed gap distances; do not infer statewide policy failure.
- **H2 (range sensitivity):** The number and length of route intervals exceeding usable vehicle range differ across lower, base and higher model-specific scenarios. Report descriptive scenario differences, not unsupported significance tests.
- **H3 (candidate marginal benefit):** At least one evidence-backed candidate zone reduces the maximum range-infeasible gap under at least one pre-defined scenario. A modelled coverage gain is not proof of land, grid or commercial feasibility.
- **H4 (status discordance, conditional):** For matched sites with valid timestamped observations, app/field availability may differ from historical installed/commissioned classification. If accessible observations are unavailable, H4 is not tested.

Do not invent p-values, confidence intervals or significance claims from a purposive corridor set or incomplete inventory.

## 9. Expected outputs and contribution

- Reconciled, traceable public fast-charging inventory for the retained Karnataka route sections.
- Separate counts and evidence for listed, installed, commissioned and point-in-time observed status.
- Directed route maps, access paths, chainage and inter-station gap distributions.
- Passenger-car range-scenario coverage results.
- Priority highway stretches and candidate charging zones, ranked by transparent marginal coverage improvement.
- A reproducible account of data gaps, exclusions and limitations.

The contribution is empirical and contextual: applying established spatial coverage methods to a bounded Karnataka passenger-car highway case while preserving status and source distinctions. It is not a new algorithm or a traffic-demand forecast.

## 10. Limitations and inference boundaries

- BEE's 26 Oct 2025 inventory is a dated snapshot; it has not yet been downloaded and parsed in this workspace.
- MHI's 2 Dec 2025 corridor annexure is OMC-specific, not a complete public/private inventory.
- Statewide OMC totals cannot be allocated to individual highway corridors.
- Installed or commissioned does not mean working now; one app/field check is not uptime.
- CAG findings are historical and based on a selected national FAME sample, not a representative sample of current Karnataka corridor stations.
- OSM is not an official highway register; route class, topology, access and snapping need raw validation.
- Certified vehicle range is not guaranteed highway usable range.
- Traffic-weighted siting requires compatible classified traffic counts; EV charging-demand claims additionally require EV-share or OD evidence.
- No sessions, utilisation, queues, waiting times, revenue, profitability, uptime, grid capacity or transformer loading will be claimed without the corresponding records.
- Candidate locations are screening zones, not approved or engineered sites.

## 11. Viva presentation outline — six slides

1. **Title and context:** Approved title; Karnataka policy's 50 km intention; MHI's 2 Dec 2025 corridor evidence gap; candidate route schematic. Explain that the sample is conditional.
2. **Problem statement:** Explain listed / installed / commissioned / app-reported / field-verified as distinct evidence categories; present the OMC corridor figures carefully; explain why the central question matters.
3. **Objectives:** Four-step flow — reconcile, assess, measure, prioritise — with one output per objective.
4. **Literature and gap:** International highway/range models, Indian GIS/siting work, freight-corridor initiatives; label the passenger-car Karnataka empirical gap provisional.
5. **Research design and data:** BEE-primary, MHI-OMC supplement, OSM network, OEM specifications, conditional status/traffic sources; show cleaning and validation pipeline.
6. **Analytical techniques and feasibility:** Deduplication, GIS network analysis, range scenarios, status checks and candidate gap ranking; separate core model from conditional traffic extension; state what is not claimed.

## 12. Likely faculty questions and defensible answers

**Why these four corridors?**  
They are candidate Bengaluru-linked corridors for which the MHI response provides OMC location/status information. Final inclusion depends on route alignment, BEE coverage, data completeness and comparability; the current records do not predetermine the sample.

**Why use BEE and MHI together?**  
BEE is the candidate primary public location inventory. MHI's annexure is an OMC-specific supplement/cross-check. We will compare dates, definitions, units and coordinates and deduplicate; we will not add the two totals.

**Does commissioned mean operational?**  
No. Commissioned is a reported implementation status. Current availability needs a timestamped app/API or field observation. Reliability over time requires repeated status or outage records.

**Why is 50 km used?**  
It is the Karnataka policy's stated intention for prominent highways. We use it as a policy comparison benchmark, not as a universal engineering standard or a substitute for vehicle-specific range analysis.

**Why road distance instead of straight-line distance?**  
Drivers must use connected, legal roads and access routes. Straight-line distance can misrepresent carriageway, interchange and service-road access.

**What is GIS contributing?**  
GIS links charger coordinates to the actual directed road network, calculates route access and chainage, identifies gaps and maps candidate zones.

**How will you choose vehicle range?**  
Use a small set of passenger-car models with verified OEM connector and range specifications. Define lower/base/higher usable-range assumptions and sensitivity tests; do not equate MIDC/ARAI range with guaranteed highway range.

**What if EV Yatra data are inaccessible?**  
Complete the core spatial coverage study using dated inventory and status categories. A timestamped app or field sample can supplement it, but it will be described as a spot check, not uptime.

**What if traffic data are unavailable?**  
Retain the spatial accessibility model. Do not call it traffic-demand optimisation. Traffic counts alone also do not establish EV charging demand without EV share or OD evidence.

**What is novel about this study?**  
The contribution is a bounded empirical assessment that reconciles dated source records, distinguishes status evidence and evaluates passenger-car route coverage on selected Karnataka highway sections. The gap remains provisional until the full literature review is complete.

**Can you recommend where stations should be built?**  
We can screen candidate zones by marginal improvement in route coverage. Actual site approval requires separate land, access, power, safety, environmental and commercial due diligence.

**Why not include urban chargers and all of Karnataka?**  
That would change the decision problem and introduce incompatible urban and highway access measures. The study is deliberately limited to selected highway segments.

## 13. Viva rubric alignment (20 marks)

| Criterion | Marks | Evidence in this package |
|---|---:|---|
| Research content — problem statement | 5 | Sections 2–3: practical problem, dated government evidence, policy context and central question |
| Research content — objectives | 5 | Section 4 and objective-to-method mapping in Section 7 |
| Research design — literature and gap | 5 | Section 5: established literature streams, bounded provisional gap and novelty caveat |
| Research design — methodology, data and techniques | 5 | Sections 6–8: units, source roles, integration rules, GIS, range scenarios, status evidence and conditional traffic extension |
| **Total** | **20** | |

## 14. Reference list and primary source register

- Bureau of Energy Efficiency. (2024, June 10). *Bid document for setting up a Project Management Unit for Public EV Charging Infrastructure in India* (GeM Bid No. GEM/2024/B/5033458). https://beeindia.gov.in/en/file/7313/download
- Comptroller and Auditor General of India. (2026). *Report No. 10 of 2026: Performance audit of the Scheme for Faster Adoption and Manufacturing of (Hybrid &) Electric Vehicles in India*. https://d1jmc0u14z2tmp.cloudfront.net/uploads/download_audit_report/2026/CAG-Report-no.-10-of-2026-English-06a7d48d05c4f65.94316820.pdf
- Government of Karnataka. (2025). *Karnataka Clean Mobility Policy 2025–30*. https://www.nitiforstates.gov.in/public-assets/Policy/policy_files/Karnataka%20Clean%20Mobility%20Policy%2C%202025-30.pdf
- Kalakanti, A. K., & Rao, S. (2022). Charging station planning for electric vehicles. *Systems, 10*(1), 6. https://doi.org/10.3390/systems10010006
- Liu, H., Li, Y., Zhang, C., Li, J., Li, X., & Zhao, Y. (2022). Electric vehicle charging station location model considering charging choice behavior and range anxiety. *Sustainability, 14*(7), 4213. https://doi.org/10.3390/su14074213
- Ministry of Heavy Industries. (2025, December 2). *Readiness of highways and expressways to support electric vehicles*. Press Information Bureau. https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548
- Ministry of Heavy Industries. (2026, March 27). *Status and expansion of EV charging infrastructure*. Press Information Bureau. https://www.pib.gov.in/PressReleasePage.aspx?PRID=2246042
- Ministry of Power. (2024, September 17). *Guidelines for Installation and Operation of Electric Vehicle Charging Infrastructure—2024*. https://www.powermin.gov.in/static/uploads/2025/07/0778e46ab2a12de26bf3d9f2239db9c1.pdf
- Sathaye, N., & Kelley, S. (2013). An approach for the optimal planning of electric vehicle infrastructure for highway corridors. *Transportation Research Part E: Logistics and Transportation Review, 59*, 15–33. https://doi.org/10.1016/j.tre.2013.08.003
- Yılmaz, H., & Yagmahan, B. (2022). Range coverage location model: An optimization model for the charging station location problem in a transportation network to cover intercity travels. *International Journal of Energy Research, 46*(2), 1538–1552. https://doi.org/10.1002/er.7268
- OpenStreetMap contributors. (n.d.). *Copyright and licence*. https://www.openstreetmap.org/copyright

**Access / validation note:** Public source pages were rechecked on 16 December 2026. This package does not represent the BEE PDF, OSM PBF, traffic files or operator feeds as raw-inspected. Raw inventory and GIS validation remain open gates from Batches 1 and 2; full systematic literature QA also remains outstanding.
