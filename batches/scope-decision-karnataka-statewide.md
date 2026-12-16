# Research scope decision: highway EV charging in Karnataka

**Decision date:** 16 December 2026  
**Status:** Working scope selected; corridor sample and final title remain subject to raw-data validation and literature review.

## 1. Working scope

**Preferred plain-language working title:** *Beyond Installation: Are EV Chargers Available on Karnataka's Highways?*

Suggested academic subtitle: *A study of charging status and route coverage on selected highway corridors.*

Study the **spatial coverage, road-network accessibility and priority gaps in public EV fast-charging infrastructure along selected major highway corridors within Karnataka**.

The main unit of analysis is a highway segment / candidate charging location, not an entire district or the state-wide urban charging market.

Candidate corridors to screen:
- Karnataka section of Bengaluru–Pune (NH-48).
- Karnataka section of Bengaluru–Hyderabad (NH-44).
- Bengaluru–Mysuru (NH-275).
- Karnataka section of Bengaluru–Chennai Expressway.

These are candidate routes, not a predetermined final sample. Retain corridors only where the Karnataka route segment, station inventory and road network can be mapped reliably. The 2 December 2025 Ministry of Heavy Industries response provides location-wise OMC charging-station information for four Bengaluru-linked corridors and reports 149 installed and 87 commissioned OMC stations across them. This is not a complete count of public/private charging sites, and “installed” must not be equated with operational. Source: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548

## 2. Decision problem

Where are the largest public fast-charging coverage gaps on selected Karnataka highway segments, and which candidate locations would improve corridor accessibility under transparent distance, charger-compatibility and vehicle-range assumptions?

The intended output is a defensible spatial shortlist of underserved segments and candidate zones for further investigation. Without compatible traffic and OD data, do not claim to forecast actual charging demand or produce a traffic-demand-optimised investment plan.

## 3. Policy motivation

The Karnataka Clean Mobility Policy 2025–30 states that fast-charging or battery-swapping infrastructure is to be provided every 50 km on highways between prominent cities, with Bengaluru–Pune and Bengaluru–Mysuru given as examples. Treat this as a policy intention / comparison benchmark, not proof of delivery or a guaranteed engineering spacing requirement.

Policy source: https://www.nitiforstates.gov.in/public-assets/Policy/policy_files/Karnataka%20Clean%20Mobility%20Policy%2C%202025-30.pdf (section 4.3.1, page 18).

The national response of 2 December 2025 also states that no comprehensive highway-readiness assessment had been carried out by the Government at that time and that corridor-wise charging data were not centrally available. This supports investigating the evidence gap but does not prove no private or academic assessments exist.

## 4. Dataset strategy: primary source plus selective supplementation

| Research variable | Primary source | Supplement / cross-check | Use and limitation |
|---|---|---|---|
| Public charging-station locations and attributes | BEE public charging inventory, snapshot labelled 26 Oct 2025 | Ministry of Heavy Industries / MoPNG location-wise annexure for four Bengaluru corridors; public CPO directory/app where verifiable | Use BEE as statewide base inventory; use corridor annexure to validate or add specific OMC records after deduplication. Do not merge counts blindly. Validate public access, commissioning and snapshot date. |
| Highway alignment and route distance | OpenStreetMap / Geofabrik road network | Official NH/expressway alignment/chainage sources if accessible | Use routed network distances and exact Karnataka segments; preserve source and route class. OSM is a community map, not an official road register. |
| Classified traffic volume / traffic intensity | IHMCL ATCC traffic survey records, if accessible | NHAI/MoRTH traffic census or toll-plaza count data with clear location, date and vehicle classes | Required only for traffic-weighted priority or demand-proxy claims. IHMCL confirms ATCC surveys capture vehicle classes, but a downloadable corridor-level dataset has not yet been verified. If unavailable, keep the analysis accessibility-based. |
| EV adoption context | VAHAN registrations at the actual available RTO/month/fuel/vehicle-class level | Official MoRTH / parliamentary tables | Context only. RTO registrations are not route-level trips or corridor EV demand. Do not spatially allocate registrations to highway segments without a defensible model. |
| Policy benchmark | Karnataka Clean Mobility Policy 2025–30 | Government replies / implementation updates | Compare network gaps against the policy's 50 km statement; do not assume implementation. |
| Roadside facilities / settlements / service nodes | OSM POIs and mapped amenities | Official wayside-amenity / fuel-station records if available | Add only when they are needed for candidate-site screening; record data completeness and do not assume every mapped POI offers land or grid access. |
| Usable range / connector compatibility | Credible vehicle/OEM specifications for selected vehicle classes; charger standards in BEE/CPO data | Technical standards and independent validation | Use transparent scenarios by vehicle class. Do not use one universal EV range. |

## 5. Data integration rules

1. Select one primary dataset for each variable.
2. Add another dataset only when it supplies a required missing field, independently validates a value, or covers a clearly identified gap.
3. Before joining, check definition, snapshot date, unit of observation, geography, coordinate reference system, identifier and licence.
4. Deduplicate charging records using operator, station/site name, coordinates, address and other available identifiers. Preserve a source-lineage field and flag unresolved conflicts; do not silently overwrite.
5. Snap charging sites to the relevant road network using a documented tolerance and manual review of borderline cases. A nearest-road spatial join alone can attach a station to the wrong carriageway, service road or parallel highway.
6. Restrict corridor analysis to the Karnataka segment unless a cross-state comparison is explicitly justified.
7. Use RTO EV registrations as contextual adoption information only. They do not identify origin-destination travel, highway traffic or charger demand.
8. Use traffic counts only when the count location, survey period and vehicle classes reasonably match the corridor segments. Do not combine incompatible annual/daily counts or vehicle classes.
9. Choose a transparent common analysis date / period. Where source snapshots differ, document the mismatch and run a sensitivity check or use only records that meet the chosen date rule.

## 6. Proposed analysis

Core analysis (can remain valid without operator session logs):
- Clean and reconcile station location records.
- Separate site, station/EVSE, connector and charging-point counts.
- Classify each record as listed, installed, commissioned/operationalised, app-reported available/unavailable at a timestamp, or field-verified at a timestamp. Do not merge these into one binary “working” field.
- Use the 1 March 2026 MHI state-level OMC aggregate (2,400 installed; 2,039 operational) as state context only; it cannot be assigned to individual highway locations.
- Seek point-in-time status from EV Yatra or individual CPO platforms and record observation timestamps; use a field-verification sample if feasible.
- Map charging locations to selected Karnataka highway segments.
- Calculate road-network gaps and station access distances.
- Compare available fast-charger power and connector compatibility.
- Test coverage under reasonable usable-range scenarios for selected vehicle classes.
- Identify underserved road segments and shortlist candidate zones.
- Compare findings to the Karnataka 50 km policy statement as a benchmark.

Conditional extension:
- If compatible IHMCL/NHAI traffic counts are obtained, add traffic-weighted segment priorities.
- If a CPO shares charging sessions / energy / repeated status logs, assess utilisation or longitudinal reliability for those participating sites only. A one-time app status or field visit is a spot check, not uptime.
- If official land and utility-capacity data are obtained, extend candidate-zone screening to practical site feasibility.

## 7. Out of scope unless evidence becomes available

- Statewide urban charging accessibility and ward-level charger equity.
- Historical uptime/reliability, actual charging demand, queues, waiting times, utilisation, revenue or profitability.
- Grid hosting capacity, feeder loading or transformer constraints.
- Land acquisition cost and commercial investment returns.
- EV origin-destination demand inferred from RTO registrations alone.

## 8. Key research caveats

- The 2 Dec 2025 parliamentary list is OMC-specific, not a complete public/private inventory.
- The BEE list is labelled as a 26 Oct 2025 snapshot; later catalogue or access dates do not make station observations current.
- Listed, installed, commissioned, operationalised, app-reported available, field-verified working and reliable over time are different statuses.
- The MHI 27 Mar 2026 OMC data report Karnataka aggregate totals of 2,400 installed over five years and 2,039 operational as at 1 Mar 2026. This does not disclose which 361-count difference records are non-operational or why, and it is not a full all-CPO or corridor-level dataset. Source: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2246042
- EV Yatra is described as showing real-time availability to users, but researcher access to a bulk API or historical status archive is not yet verified. OCM's equipment status is explicitly not live.
- Station, EVSE, connector and charging-gun counts are not interchangeable.
- Vehicle range varies by model, vehicle class, load, terrain, speed, temperature, battery age and reserve requirements.
- OSM completeness and coordinate quality must be checked before routing.
- The Karnataka policy's 50 km statement is a policy benchmark, not evidence that spacing has been implemented or a universal range guarantee.
- Traffic data access remains unresolved. The core study must not depend on obtaining confidential operational data.

## 9. ISA working title

**Are Karnataka's Highways Ready for Electric Cars?**

Subtitle: *Assessing public charging availability and route coverage on selected corridors.*

This is the approved title for the ISA presentation. The complete ISA-facing problem statement, objectives, provisional research gap, methodology, sources and techniques are fixed in `viva/isa-baseline.md`. Later research may document a material reason for an amendment separately, but must not silently change the ISA baseline.



## CAG and EV Yatra operational status evidence added for ISA baseline

The CAG Report No. 10 of 2026 documents historical evidence relevant to the difference between installed and usable charging infrastructure:
- Joint physical inspection of 104 FAME-related charging stations/chargers during February–July 2023 found issues such as chargers not powered, removed, damaged, or staff not familiar with the charging procedure (para 4.5.3).
- The audit found EV Yatra did not display real-time station status during the period examined (para 6.3.2.3).
- BEE's April 2024 reply described app functionality limitations and a lack of mandatory reporting at that time. The Ministry's February 2025 reply said revised September 2024 guidelines provided non-confidential open APIs and OMC charging stations had been onboarded. The CAG acknowledged the revisions but stated that real-time information for all public charging stations would still add value.

This is historical audit evidence, not a current sample of the selected corridors. Current API availability and station-level status coverage must be tested. The BEE PMU procurement specification dated 10 June 2024 describes API/OCPI fields intended to include real-time charger status, session-wise daily energy sales, monthly metered energy and downtime. Specification does not establish current research access.

Primary sources:
- CAG Report No. 10 of 2026: https://d1jmc0u14z2tmp.cloudfront.net/uploads/download_audit_report/2026/CAG-Report-no.-10-of-2026-English-06a7d48d05c4f65.94316820.pdf
- BEE EV Yatra PMU specification: https://beeindia.gov.in/en/file/7313/download
