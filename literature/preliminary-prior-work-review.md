# Preliminary prior-work review: highway EV charging research

**Search date:** 16 December 2026  
**Status:** Preliminary targeted search, not a completed systematic literature review. The next literature batch must expand database coverage, check full texts, and document inclusion criteria.

## 1. Main conclusion

The general research problem is well established internationally: locating and sizing EV charging stations on intercity highways using road networks, range constraints, flow coverage, origin-destination (OD) demand, user behaviour and investment/service constraints.

Indian literature also contains substantial overlap in GIS-MCDM site suitability and charging-station placement. A Bengaluru-based 2022 paper already examines charging-station planning and a synthetic Bengaluru planning area.

The more defensible potential contribution is therefore a **specific empirical corridor assessment for Karnataka**, not a new general algorithm or the first highway EV charging placement study. The candidate gap is an up-to-date, record-reconciled assessment of publicly listed/commissioned passenger-EV fast-charging access on Karnataka highway segments, comparing current inventory, actual route-network coverage, vehicle-specific usable-range scenarios and documented planned toll-plaza locations. This remains provisional until a systematic review and raw dataset audit are completed.

## 2. International highway/intercity research

| Study | Main method and scope | Implication for the present project |
|---|---|---|
| Sathaye & Kelley (2013), “An approach for the optimal planning of electric vehicle infrastructure for highway corridors,” Transportation Research Part E, DOI: https://doi.org/10.1016/j.tre.2013.08.003 | Continuous facility-location models for highway corridors; Texas Triangle case; discusses demand uncertainty and deployment. | Highway corridor facility location is not new. |
| Xu, Yang & Wang (2020), “Mitigate the range anxiety: Siting battery charging stations for electric vehicle drivers,” Transportation Research Part C, DOI: https://doi.org/10.1016/j.trc.2020.02.001 | Mixed-integer programming; path deviation and range anxiety; real-life Texas highway network. | Range anxiety and path deviation are established location-planning criteria. |
| Yılmaz & Yagmahan (first published 14 Sep 2021; journal issue 2022), “Range coverage location model: An optimization model for the charging station location problem in a transportation network to cover intercity travels,” International Journal of Energy Research, DOI: https://doi.org/10.1002/er.7268 | Range Coverage Location Model and RCLM-Max for connecting intercity routes under vehicle range constraints. | Direct methodological overlap with corridor range-coverage analysis. |
| Liu et al. (2022), “Electric Vehicle Charging Station Location Model considering Charging Choice Behavior and Range Anxiety,” Sustainability 14(7), 4213, DOI: https://doi.org/10.3390/su14074213 | Flow-capturing location model for expressway/national-highway intercity trips; driver charging choices and range anxiety; Tabu-search solution; evaluates a hypothetical 25-node network and a Jilin expressway application. | Direct precedent for intercity fast-charger placement, flow capture and range sensitivity. |
| Zeng et al. (2024), “Optimal en-route charging station locations for electric vehicles with heterogeneous range anxiety,” Transportation Research Part C, 158, 104459, DOI: https://doi.org/10.1016/j.trc.2023.104459 | Mixed-integer linear model for intercity highways; heterogeneous driving ranges and route/trip-mode choices; investment budget. | Heterogeneous range and route choice are already established research dimensions. |
| “A bi-level programming model for inter-city charging station location with heterogeneous range anxiety” (Energy, 2025), DOI: https://doi.org/10.1016/j.energy.2025.134619 | Bi-level model; tests Nguyen-Dupuis network and Anhui expressway network. | Close overlap with an optimisation-led intercity placement study. |
| Jovanovic, Bayhan & Bayram (2026), “Optimizing Electric Vehicle Charging Infrastructure on Highways: A MILP Model for Balanced Demand Allocation,” International Journal of Energy Research, DOI: https://doi.org/10.1155/er/9945830 | Highway location and charger sizing using OD demand sharing, service-level constraints and charger power scenarios; U.S. I-70 and I-95 case studies; uses geography and demographics and a gravity-based flow proxy. | Even a more advanced OD-allocation and capacity optimisation is already published. Avoid claiming that a new location/capacity MILP alone is novel. |

## 3. Indian academic studies

| Study | Main contribution | Relevance / distinction |
|---|---|---|
| Kalakanti & Rao (2022), “Charging Station Planning for Electric Vehicles,” Systems 10(1), 6, DOI: https://doi.org/10.3390/systems10010006 | Compares clustering approaches (K-means, GMM, OPTICS, spectral clustering) and charging-need estimation; uses real charging data for Austin and a **synthetic/greenfield Bengaluru planning area**. | Important local precedent. It is urban planning rather than highway corridor analysis; Bengaluru EV/station inputs in the experiment are synthetic. |
| Rashmitha et al. (2026), “A novel multi-criteria framework for selecting optimal sites for electric vehicle charging stations from a sustainable perspective: evidence from India,” Environment, Development and Sustainability, DOI: https://doi.org/10.1007/s10668-024-05746-4 | Telangana case; GIS suitability with 12 criteria; CRITIC and Entropy weighting; TOPSIS and WASPAS ranking; sensitivity and comparison analysis. | Indian GIS-MCDM siting is already studied, but this is not a dedicated highway network coverage assessment. |
| Roy, Sushma & Yenugula (2025), “Optimized placement of electric vehicle charging stations considering sustainable utility criteria functions: An integrated GIS, MCDM, metaheuristics approach,” Sustainable Cities and Society 134, 106895, DOI: https://doi.org/10.1016/j.scs.2025.106895 | Bhubaneswar smart-city case; utility, land use, connectivity, grid access, accessibility and land cost; CRITIC/Entropy and multi-swarm particle-swarm optimisation. | Strong overlap with candidate-site suitability/ranking, but urban rather than highway-corridor planning. |
| Subash & Narmadhai (2025), “Optimal location for electric vehicle charging station using multiobjective assessment method,” Sustainable Energy Research 12, 36, DOI: https://doi.org/10.1186/s40807-025-00184-w | North Coimbatore urban site ranking using T2NN and COPRAS, including expert judgement on traffic, land, grid and user demand. | Confirms Indian urban site selection under data scarcity; not a corridor-network study. |
| Panwar & Sinha (available online 28 Jul 2026; issue Sep 2026), “An integrated spatial framework for electric vehicle charging station deployment to support transport sector decarbonization in India,” Sustainable Energy, Grids and Networks 47, 102448, DOI: https://doi.org/10.1016/j.segan.2026.102448 | GIS-MCDA suitability combined with grid-level estimated EV distribution; grid priority ranking and phased rollout; ROC AUC reported as 0.908. | Very recent Indian spatial deployment framework; broad/grid-based rather than a route-specific passenger highway network assessment. |

## 4. Indian government and implementation precedents

### 4.1 Ministry of Heavy Industries corridor response — 2 December 2025

The Government of India reported OMC charging-station data for four Bengaluru-linked corridors:

| Corridor | Installed | Commissioned | Total |
|---|---:|---:|---:|
| Bengaluru–Chennai Expressway | 26 | 4 | 30 |
| Bengaluru–Hyderabad (NH-44) | 41 | 23 | 64 |
| Bengaluru–Mysuru (NH-275) | 22 | 11 | 33 |
| Bengaluru–Pune (NH-48) | 60 | 49 | 109 |
| Total | 149 | 87 | 236 |

The reply says corridor-wise data were not centrally available and explicitly states that no specific study to determine adequacy on these routes had been conducted at that time. It also says private entities install chargers. The annexure provides location-wise OMC records.

Source: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548

Interpretation: This is an unusually useful official empirical starting point and supports a potential corridor-adequacy evidence gap in the public passenger charging context. The counts are OMC-specific, not the full public/private inventory. Installed and commissioned are different statuses and neither should automatically be interpreted as currently operational.

### 4.2 PSA zero-emission trucking priority corridors — May 2025

The Office of the Principal Scientific Adviser, with knowledge partners, published “India’s Priority Corridors for Zero-Emission Trucking.” It assessed freight corridors using toll-transaction data, traffic volume, goods movement, alternative transport modes, logistics/industrial activity, field surveys, truck-driver and fleet-operator interviews, infrastructure and stakeholder alignment. Chennai–Bengaluru ranked fourth among the top ten corridors; Hubballi–Chitradurga also appeared in the 24-corridor shortlist.

Report: https://efastindia.org/sites/default/files/2025-05/India%E2%80%99s%20Priority%20Corridors%20for%20Zero-Emission%20Trucking.pdf

Interpretation: This is a direct highway-corridor planning precedent, but its focus is zero-emission freight trucks and corridor readiness, not public passenger-EV charging access.

### 4.3 PSA RE-Charge Ready Reckoner — October 2026

The Office of the PSA’s “RE-Charge Ready Reckoner: A Handbook on Renewable Energy Integration for Zero Emission Truck Charge Parks” includes two corridor case studies:
- Chennai–Bengaluru (348 km)
- Solapur–Vijayapura (98 km)

It uses IHMCL toll data for 2022–23 and truck battery/charging assumptions. For Chennai–Bengaluru it uses 20 km spacing and scenarios in which 25%, 50% or 100% of the relevant truck traffic becomes electric; it estimates charging energy, station count and charger capacity.

Report: https://www.psa.gov.in/CMS/web/sites/default/files/2026-10/RE%20charge%20Ready%20reckoner_Final_12-10-2026.pdf

Interpretation: This is a recent government truck-charge-park case study on the same broad corridor, so the project must not claim to be the first analysis of charging infrastructure on Chennai–Bengaluru. It is not an audit of the existing public passenger-EV fast-charging network.

### 4.4 BESCOM / NHAI NH-48 toll-plaza proposal — December 2022

A BESCOM draft pilot proposal identifies ten tentative toll-plaza locations on Bengaluru–Pune NH-48 within Karnataka limits, with two 120 kW CCS2 fast chargers proposed at each location. The document says locations would be finalized following joint survey and inspection; it is a proposal, not proof that the facilities were commissioned.

Source: https://nhev.in/pdf/MESCOP.pdf

Interpretation: Site identification/planning has already been carried out for this corridor. A paper limited to “identify ten possible toll-plaza sites” would add little. A stronger study would compare proposed locations with later listed/commissioned station records and test residual corridor coverage gaps.

### 4.5 BESCOM Land Aggregator Portal

BESCOM describes its land aggregator portal as a facilitation platform connecting landowners with prospective CPOs, and provides layouts for public fast-charging station models, including highway models.

Source: https://evkarnataka.bescom.org/EVPCS/EVCharging.jsp

Interpretation: Useful implementation context and potentially a source of candidate-site criteria; not a public station-session or operational performance database.

## 5. What this means for our paper

### Current proposed paper (as of this review)

A GIS/network-based empirical assessment of public EV fast-charging coverage and priority locations on selected Karnataka highway sections.

Planned evidence:
1. BEE public charger inventory as the main location/attribute source (raw file validation still pending).
2. MHI corridor annexure as an OMC-specific supplement/cross-check, with deduplication and source lineage.
3. BESCOM/NHAI NH-48 draft toll-plaza proposal as a planned-site layer, not commissioned sites.
4. OSM / validated official highway geometry for actual route distance and station-to-road access.
5. IHMCL/NHAI classified traffic only if actual comparable corridor data are obtained; otherwise no traffic-demand claim.
6. Vehicle-specific usable-range scenarios based on credible vehicle specifications; avoid a single universal range.
7. Karnataka Clean Mobility Policy 50 km statement as a policy benchmark, not proof of implementation.

Core outputs:
- Verified public charger inventory along selected Karnataka highway segments.
- Distances between listed/commissioned compatible fast-charging sites and route-access distances.
- Corridor coverage gaps under transparent vehicle-range assumptions.
- Comparison of listed/commissioned infrastructure with available planned toll-plaza sites and the policy benchmark.
- A shortlist of candidate underserved roadside/toll-plaza zones, conditional on the criteria actually evidenced.

### Important scope distinction

The current paper should preferably focus on **public fast-charging access for intercity passenger electric cars** if we want to distinguish it from the recent PSA zero-emission truck work. This is a recommended refinement, not yet a confirmed user decision. If the paper instead studies electric trucks, the PSA 2025 and 2026 work becomes a very close direct precedent and the question must shift to a narrower implementation or comparative assessment.

### Claims we must avoid

- “No one has studied EV charging station placement.”
- “This is the first highway EV charging optimisation study.”
- “This is the first Karnataka highway charging study” without systematic review and a precise definition.
- “Current corridor demand” inferred from RTO EV registrations.
- “Optimised for traffic/demand” if traffic or OD inputs are unavailable.
- “Operational” based only on an inventory record labelled installed.
- “Under-utilised” without charging sessions or energy data.

## 6. Provisional research gap statement

A defensible working gap is:

> Prior studies have developed highway charging-location and range-coverage models internationally, while Indian studies have applied GIS-MCDM and other siting methods mainly to urban or broad spatial deployment settings. Indian government work has also prioritised zero-emission truck corridors and modelled truck charge-park requirements on Chennai–Bengaluru and Solapur–Vijayapura. However, the preliminary search did not identify a peer-reviewed, current, corridor-level empirical audit of publicly listed/commissioned passenger-EV fast-charging access across selected Karnataka highway segments that reconciles national charger inventory records with corridor-specific government locations and planned highway sites, then tests real road-network coverage against vehicle-specific usable-range scenarios. This potential gap must be validated through a systematic search and full-text review before being presented as the final research gap.

## 7. Immediate research design implication

Do not add complex MILP/PSO/AHP algorithms merely to look novel. The literature already contains these techniques. The strongest defensible MBA case study is likely a transparent, decision-oriented spatial assessment with reproducible data reconciliation, corridor gap measurement and a practical candidate-site shortlist. Add a traffic-weighted optimisation layer only if compatible traffic data are actually available.
