# ISA baseline — Karnataka highway EV charging study

**Status:** Fixed for the ISA presentation. Further source validation and research may refine the eventual paper, but the agent must not silently change this ISA baseline.

## 1. Final working title

# Are Karnataka's Highways Ready for Electric Cars?

**Subtitle:** Assessing public charging availability and route coverage on selected corridors.

This title is intentionally plain-language. It describes the practical question rather than advertising a particular technical method.

## 2. Study scope

- **Geography:** Selected Karnataka sections of four Bengaluru-linked highway corridors: Bengaluru–Pune (NH-48), Bengaluru–Hyderabad (NH-44), Bengaluru–Mysuru (NH-275), and Bengaluru–Chennai Expressway.
- **Final route sample:** These are the initial candidate corridors. Retain routes only after checking the raw station file, route alignment and source completeness.
- **Vehicle focus:** Passenger electric cars.
- **Infrastructure focus:** Public fast-charging facilities compatible with the selected passenger-car charging standards. Exclude home charging, private fleet depots, battery-swapping and freight-truck charging from the core analysis unless later evidence justifies an extension.
- **Main decision:** Identify route stretches where public fast-charging access is weak, distinguish recorded installation/commissioning from point-in-time availability, and prioritise locations for further investigation.

## 3. Central research question

**To what extent do public fast-charging facilities provide accessible route coverage and point-in-time availability for passenger electric cars on selected Karnataka highway sections, and where should improvements be prioritised?**

## 4. Problem statement — ISA version

For intercity electric-car travel, drivers need public fast-charging facilities that are suitably spaced, compatible with their vehicles, accessible from the highway and available when required. A station appearing in an inventory does not by itself prove that it has been commissioned, that its connector is suitable for a passenger car, or that it is available when a driver reaches the location.

The Ministry of Heavy Industries reported 236 Oil Marketing Company charging-station records across four Bengaluru-linked highway corridors in December 2025, with 149 recorded as installed and 87 as commissioned. The same response stated that no specific study to determine the adequacy of charging infrastructure on those routes had been conducted at that time. These figures cover the named OMCs, not every public or private charging operator.

The Comptroller and Auditor General's FAME performance audit (Report No. 10 of 2026) documents why implementation status needs to be checked rather than assumed. Joint inspections of 104 charging stations/chargers during February–July 2023 found issues such as equipment not powered, removed, damaged or not properly understood by site personnel. The audit also found that the EV Yatra app did not show real-time status during the period examined. The Ministry subsequently reported revised September 2024 guidelines with non-confidential open-API provisions and OMC onboarding by February 2025. This is a historical audit finding and a subsequent policy response; the current completeness and researcher accessibility of live status data still need to be tested.

Karnataka's Clean Mobility Policy 2025–30 states that fast-charging or battery-swapping infrastructure will be provided every 50 km on highways between prominent cities. This is a policy intention, not evidence that the spacing has been achieved. Therefore, an evidence-based assessment is required to reconcile charging-location records, distinguish installation and commissioning status from current availability, measure actual road-network coverage and identify underserved highway stretches.

## 5. Research objectives

1. **Develop a reconciled inventory** of public passenger-car fast-charging locations on the selected Karnataka highway sections by combining the BEE public charging inventory with corridor-specific government records, while removing duplicates and retaining source provenance.
2. **Assess implementation and availability status** by distinguishing listed, installed, commissioned, app-reported available/unavailable and field-verified status, with timestamps wherever observed.
3. **Measure route coverage and charging gaps** using road-network distances, charger compatibility and transparent usable-range scenarios for selected passenger electric cars, while comparing the result with Karnataka's 50 km policy benchmark.
4. **Identify and prioritise underserved highway stretches and candidate locations** based primarily on the improvement in route coverage and only those additional site criteria supported by reliable data.

## 6. Literature review and preliminary research gap

### What prior research establishes

- **Sathaye and Kelley (2013)** develop continuous facility-location methods for planning electric-vehicle infrastructure along highway corridors and discuss demand uncertainty and implementation.
- **Yılmaz and Yagmahan (2022)** develop a Range Coverage Location Model to connect intercity travel routes under vehicle-range constraints.
- **Liu et al. (2022)** model intercity highway/expressway charging-station placement while considering charging-choice behaviour and range anxiety.
- **Kalakanti and Rao (2022)** study charging-station planning and need estimation. Their paper includes a greenfield Bengaluru planning area, but it is an urban planning exercise and its Bengaluru inputs are synthetic.
- Indian government work has also examined zero-emission freight corridors and truck charge-park requirements. This is an important precedent, but it is not the same as passenger-car fast-charging access on the selected Karnataka route sections.

### Provisional research gap

Prior studies have developed highway charging-location and range-coverage models internationally, while Indian research includes urban charging-station planning and GIS-based site-suitability studies. Government studies have also examined zero-emission freight corridors. The preliminary search has not yet identified a current empirical audit of public passenger-car fast-charging access across selected Karnataka highway sections that reconciles BEE and corridor-specific government records, distinguishes installation/commissioning from point-in-time availability, measures actual road-network coverage and identifies priority gaps under passenger-car range scenarios.

This is a **potential**, not a proven, research gap. The full literature search and full-text review are still in progress. Do not claim this is the first study of highway EV charging or station placement.

## 7. Proposed research design and methodology

### Research design

An applied, descriptive and spatial case study using secondary government datasets and road-network information, supplemented by timestamped availability observations if accessible. The core design remains valid without proprietary charging-session records.

### Study units

- Charging site / retail outlet
- Charging station / EVSE / connector (kept distinct)
- Highway segment
- Candidate charging-location zone

### Data sources and roles

| Data requirement | Primary source | Supplement / verification | Key limitation |
|---|---|---|---|
| Charging locations and technical details | BEE public charging-station inventory (snapshot labelled 26 Oct 2025) | MHI corridor-specific OMC annexure (2 Dec 2025) | BEE raw file still needs parsing. MHI annexure is OMC-specific, not the complete public/private market. Deduplicate and retain provenance. |
| Installed / commissioned status | MHI corridor annexure | Operator confirmation / field check | These historical categories do not prove present-day availability. |
| Live / historical charger status | EV Yatra API/OCPI or participating CPO data, if accessible | Timestamped app checks and a documented field-check sample | BEE's 10 Jun 2024 procurement specification describes API/OCPI fields for real-time status, energy and downtime. CAG's 2026 audit records earlier EV Yatra deficiencies and later Ministry changes. A functioning, accessible endpoint and data coverage must be confirmed. |
| Highway geometry and road distance | OpenStreetMap / Geofabrik road network | Official highway alignment / chainage where accessible | OSM is a community-maintained network; validate route classification, connectivity and station snapping. |
| Vehicle range / charging compatibility | OEM specifications for selected passenger-car models | Relevant technical standards | Model-specific values; manufacturer range is not automatically real-world usable range. Test transparent scenarios. |
| Policy benchmark | Karnataka Clean Mobility Policy 2025–30, section 4.3.1 | Subsequent implementation updates if available | 50 km is a policy intention, not a measured status or universal range requirement. |
| Traffic volume (conditional) | IHMCL / NHAI classified traffic counts, if actually obtainable | Compatible toll-plaza or official traffic records | Use only with matching location, time period and vehicle class. Without these data, do not claim traffic-demand optimisation. |

### EV Yatra data-access clarification

BEE's PMU procurement specification dated 10 June 2024 states that the EV Yatra portal should share API/OCPI access for real-time charger status, session-wise daily energy sold per charger, monthly metered energy and downtime incidences. The CAG audit (Report No. 10 of 2026, paragraph 6.3.2.3) documents that real-time status was absent in the earlier audit period; it records the Ministry's February 2025 reply that revised guidelines included non-confidential APIs and that OMC stations had been onboarded. These sources establish a credible route to investigate, **not proof that a complete historical API is currently available to this research project**.

### Data integration rules

1. Use one primary dataset per variable.
2. Add another source only to supply a necessary field or independently verify a record.
3. Before merging, compare the reference date, geographic extent, definition, unit of observation, coordinate quality, identifiers and licence.
4. Deduplicate station sites using operator, name, coordinates and address. Preserve source lineage and unresolved conflicts.
5. Keep 'listed', 'installed', 'commissioned', 'app-reported available', 'field-verified' and 'reliable over time' as separate states.
6. Do not use RTO registrations as highway trips or corridor demand.
7. Do not combine traffic counts with incompatible locations, dates or vehicle classes.

## 8. Analytical techniques

1. **Data cleaning and reconciliation:** standardise records, identify duplicates, check coordinates, classify charger type/power/connector and preserve source lineage.
2. **GIS mapping and road-network analysis:** map eligible locations to the correct route; calculate station-to-road access distances and distances between successive compatible charging sites.
3. **Coverage and range scenarios:** identify large gaps and test route continuity using lower, base and higher usable-range scenarios for selected passenger-car models.
4. **Status analysis:** summarise installed/commissioned categories and timestamped app/API or field observations. Repeated logs may support an observed availability profile; a single check cannot establish uptime.
5. **Candidate-location prioritisation:** rank underserved stretches by expected improvement in route coverage and other documented criteria such as highway access or roadside amenities. Traffic weighting is conditional on suitable traffic records.

## 9. Expected outputs

- Reconciled map and table of public fast chargers on selected Karnataka highway sections.
- Separate counts for listed, installed, commissioned and status-checked records.
- Road-network distance and charging-gap analysis.
- Passenger-car range-scenario coverage maps.
- A shortlist of priority highway stretches / candidate charging zones for further investigation.
- Clear data-quality and access limitations.

## 10. Boundaries and limitations

The study will not claim actual highway EV demand from RTO registration figures. It will not estimate queues, waiting time, utilisation, commercial viability or long-run uptime without suitable operator records. Point-in-time app or field checks are not uptime. Candidate locations are screening recommendations, not engineering approvals; land ownership and grid connection capacity require separate assessment. Traffic-weighted modelling is conditional on compatible traffic counts.

## 11. ISA assessment alignment

The ISA message specifies:

| Assessment component | Marks | Where addressed |
|---|---:|---|
| Problem statement: clarity, relevance and academic significance | 5 | Sections 3–4 |
| Research objectives: precision, clarity and alignment | 5 | Section 5 |
| Literature review and research-gap identification | 5 | Section 6 |
| Research design, methodology, data sources and analytical techniques | 5 | Sections 7–10 |

**Total: 20 marks.** The ISA instruction also requires presentation of the research title and upload of the PPT to PESU Academy. The PPT is prepared separately; submission to PESU Academy remains the student's action.

## 12. Selected references

- Bureau of Energy Efficiency. (2024, June 10). *Bid document for setting up a Project Management Unit for Public EV Charging Infrastructure in India* (GeM Bid No. GEM/2024/B/5033458). https://beeindia.gov.in/en/file/7313/download
- Comptroller and Auditor General of India. (2026). *Report No. 10 of 2026: Performance audit of the Scheme for Faster Adoption and Manufacturing of (Hybrid &) Electric Vehicles in India*. https://d1jmc0u14z2tmp.cloudfront.net/uploads/download_audit_report/2026/CAG-Report-no.-10-of-2026-English-06a7d48d05c4f65.94316820.pdf
- Government of Karnataka. (2025). *Karnataka Clean Mobility Policy 2025–30*. https://www.nitiforstates.gov.in/public-assets/Policy/policy_files/Karnataka%20Clean%20Mobility%20Policy%2C%202025-30.pdf
- Kalakanti, A. K., & Rao, S. (2022). Charging station planning for electric vehicles. *Systems, 10*(1), 6. https://doi.org/10.3390/systems10010006
- Liu, H., Li, Y., Zhang, C., Li, J., Li, X., & Zhao, Y. (2022). Electric vehicle charging station location model considering charging choice behavior and range anxiety. *Sustainability, 14*(7), 4213. https://doi.org/10.3390/su14074213
- Ministry of Heavy Industries. (2025, December 2). *Readiness of highways and expressways to support electric vehicles*. Press Information Bureau. https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548
- Sathaye, N., & Kelley, S. (2013). An approach for the optimal planning of electric vehicle infrastructure for highway corridors. *Transportation Research Part E: Logistics and Transportation Review, 59*, 15–33. https://doi.org/10.1016/j.tre.2013.08.003
- Yılmaz, H., & Yagmahan, B. (2022). Range coverage location model: An optimization model for the charging station location problem in a transportation network to cover intercity travels. *International Journal of Energy Research, 46*(2), 1538–1552. https://doi.org/10.1002/er.7268

**ISA freeze rule:** This is the approved ISA baseline. The research agent may continue raw-data validation, data-access checks, systematic literature review and other remaining research tasks. It must not silently change the title, core question, objectives or ISA scope. If new evidence creates a material reason to change them, record a proposed change separately and explain the evidence; do not overwrite this baseline.
