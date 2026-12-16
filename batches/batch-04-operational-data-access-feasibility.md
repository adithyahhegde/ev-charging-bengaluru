# Batch 4 — Operational data-access feasibility and station-status evidence

**Research date:** 16 December 2026  
**Status:** Completed at public-source and data-access feasibility level. No private CPO/utility feed has been obtained and no organisation has been contacted.

## 1. Executive finding

The existing datasets do **not** establish whether every listed highway charger is working now.

The key distinctions are:
- **Listed:** included in a directory/inventory.
- **Installed:** equipment reported as physically installed.
- **Commissioned:** formally placed into service according to the reporting agency.
- **Operational at a timestamp:** able to provide charging service at the time checked.
- **Available:** a compatible EVSE/connector is not occupied and can be used.
- **Reliable:** operational performance measured across a period, requiring repeated status observations or service records.
- **Utilised:** supported by session/energy records, not by an inventory listing.

The BEE inventory is a snapshot labelled 26 October 2025 and does not provide live availability. The MHI corridor annexure distinguishes installed and commissioned OMC sites but does not establish present-day uptime. A third-party API has parsed the BEE PDF into searchable records, but its own documentation confirms that it is still the same October 2025 snapshot and does not contain live availability, booking, prices or opening hours.

A particularly important new source is CAG Report No. 10 of 2026 on FAME charging infrastructure. It documents non-functional or removed equipment, inadequate power, non-functional central management systems and the absence of real-time status in the BEE/EV Yatra database at the time examined. Its physical-inspection sample is national and dates from February–July 2023, so its failure rates cannot be applied to Karnataka's current highway stations. It nevertheless demonstrates why "listed" or even "commissioned" must not be treated as proof of current working condition.

## 2. What each source can and cannot establish

| Source | Status/data fields evidenced | Can it prove a station is working now? | Research use |
|---|---|---|---|
| BEE public charging inventory (snapshot till 26 Oct 2025) | Station/site, operator, coordinates, charger type, power and connector details as parsed by a third party | No. It is a dated static inventory. | Main location/technical inventory, after raw-file validation. |
| MHI/PIB parliamentary corridor annexure (2 Dec 2025) | OMC site names/locations and separate Installed and Commissioned columns for four Bengaluru-linked corridors | No. Commissioned is not a current live status or uptime measure. | Corridor-specific supplement and status-history clue; verify records against BEE and operators. |
| EV Yatra (BEE app) | Official app description advertises location, charger type, availability, tariff, service fee and slot booking features | Not established from a complete public bulk feed. CAG's later audit records that real-time status was absent from the database it examined and app features were not fully functional at that time. | Potential manual verification lead, not yet a reproducible historical dataset. |
| EV Mithra (BESCOM app) | BESCOM app listing says users in Karnataka can locate, charge and pay at BESCOM chargers; app updated 27 Nov 2026 | App existence and end-user functionality do not establish a downloadable historical status feed or all-CPO coverage. | Possible spot-check source for BESCOM-operated sites only; not the master inventory. |
| Third-party India EV Charging Stations API | Machine-readable search of BEE snapshot, filters for state/district/operator/connector/vehicle/power | No. API documentation explicitly says it does not contain real-time availability. | Convenient reproducible access to the BEE-derived snapshot, with attribution; not an independent source and not official BEE. |
| CAG FAME performance audit, Report No. 10 of 2026 | Project implementation records, joint physical inspections, CMS/power/installation problems, limited utilisation observations | It provides historical physical inspection evidence for sampled FAME assets, not current status for our candidate corridors. | Strong justification for separating commissioned status from actual operability; not a Karnataka corridor uptime dataset. |
| BESCOM Land Aggregator Portal | Proposed highway charger layouts and facilitation of landowners/CPOs | No. Portal is not the operating/maintenance authority and says BESCOM is not responsible for establishment, operation or maintenance under that facilitation platform. | Candidate-site implementation context, not live operational status. |
| IHMCL ATCC / NHAI traffic sources | Existence of traffic-survey programme and vehicle-class counting capability | Not relevant to station operability; usable corridor-level downloadable counts remain unverified. | Traffic-weighted siting only if a compatible data file is secured. |
| CPO/CSMS data via OCPP/OCPI | Protocols can carry status notifications, transactions, meter values, sessions and error/maintenance information depending on version/configuration | Potentially yes, if the operator provides authenticated live or historical records and the equipment is integrated/configured. No corridor operator feed has been obtained. | Permission-based extension for timestamped status, uptime and utilisation. |

## 3. CAG findings: why operational validation matters

CAG Report No. 10 of 2026, Chapter IV and section 6.3.2.3, is especially material.

### 3.1 Physical inspections (February–July 2023)

CAG and implementing agencies jointly inspected 104 charging stations/chargers (BHEL 20, REIL 72 and EESL 12). The audit table recorded:
- 38 of 104 (36.54%) as not powered / unable to be switched on.
- 20 of 104 (19.23%) as chargers removed from site (the table includes further detail in brackets).
- 89 of 104 (85.58%) with a non-functional CMS.
- 3 damaged chargers (2.88%).

The report also described insufficient sanctioned load, chargers disconnected from power, missing equipment, inadequate staff awareness and other operational deficiencies.

**Critical limitation:** this was a selected national sample of FAME-funded assets, not a random survey of all Indian chargers, not Karnataka-specific and not a 2026 inspection. These percentages must not be used as an estimated failure rate for our highway corridor inventory.

### 3.2 Utilisation records in the same sample

CAG's table for the 104 inspected stations recorded 43 REIL sites and six BHEL sites where no vehicle had charged; 19 REIL chargers had been removed; and ten REIL sites had no vehicle-charging information. Charging was recorded at 14 BHEL and 12 EESL sites. This is historical programme-specific evidence, not a current corridor usage dataset.

### 3.3 BEE / EV Yatra database gap

CAG found that the BEE database/EV Yatra app it audited did not include real-time station status. It noted that CPOs were not then mandated to report to BEE/SNA, and that app features were not fully functional due to filtering/security protocols. The Ministry subsequently described the September 2024 guidelines' open API provision and onboarding of public-entity/OMC stations. The CAG nevertheless recommended real-time status and reservation capability.

Interpretation: an app may advertise real-time functions, and a later policy may require/encourage API sharing, but neither proves that a complete, accessible, timestamped, all-operator live feed exists today. The present public API we found is a parsed static BEE snapshot, not the national live status feed.

## 4. Access routes and what to request

### A. BEE / Central Nodal Agency

**Request/verify:**
1. Latest machine-readable national public charging station dataset and extraction date.
2. Stable station, EVSE and connector identifiers, with clear distinction between them.
3. Operator name, site name, coordinates, public-access status, charger type, connector standard and per-gun rated power.
4. Status definitions and status-update timestamp, if available.
5. API documentation, endpoint access conditions, update frequency, data dictionary and licence.
6. Historical status availability and whether station-status records can be provided at hourly/daily intervals for the selected Karnataka corridor sites.

**Fallback:** use BEE's dated static inventory and clearly label it as a directory snapshot, not operational proof.

### B. BESCOM / Karnataka State Nodal Agency and other relevant ESCOMs

BESCOM is the named Karnataka State Nodal Agency in the 2025–30 policy. Its Land Aggregator Portal says its role there is facilitative and disclaims responsibility for operation/maintenance under that portal. BESCOM's EV Mithra app is a consumer access/payment route for BESCOM chargers, but a public downloadable status history has not been identified.

**Request/verify:**
1. Latest list of BESCOM-owned/operated public chargers on selected corridors, with stable IDs and coordinates.
2. Distinguish BESCOM-operated from privately operated chargers merely within BESCOM's distribution area.
3. Commissioning date, public-access status, last maintenance date and current operating status with timestamp.
4. Historical outage/availability records, if retained.
5. Session count and energy delivered per EVSE/month, aggregated and anonymised, if release is permitted.
6. Clarify whether BESCOM EV Mithra exposes a documented public API or data export, and what its coverage includes.
7. Identify the appropriate DISCOM for stations on each selected corridor; do not assume BESCOM serves the whole route.

**Fallback:** app-based/manual checks on a stratified sample of candidate sites, recording exact check date/time and evidence. Such checks establish status only at that moment and cannot establish historical uptime.

### C. Individual CPOs / OMCs

**Request/verify:**
1. Stable station/EVSE/connector IDs and exact location.
2. Public-access and commissioning status, with definitions.
3. Timestamped status logs, including Available, Preparing, Charging, Suspended, Faulted, Unavailable or operator-specific equivalent; map to a common schema only after checking protocol/version.
4. Planned/unplanned downtime, outage start/end, fault category and maintenance/restoration timestamps.
5. Anonymised monthly session counts, energy delivered and charger-hours available.
6. Whether data are sourced from CSMS/OCPP, OCPI or a proprietary platform; version, sampling frequency and retention period.
7. Permission to publish only aggregated corridor-level measures.

**Fallback:** use no uptime/utilisation claims; retain status as unknown and run a coverage analysis on documented inventory locations.

### D. IHMCL / NHAI

**Request/verify:** ATCC or toll-plaza classified counts with plaza/chainage/coordinates, direction, vehicle class, date range, aggregation interval and survey methodology. A total daily count without vehicle classes or precise location may be insufficient for a traffic-weighted model.

**Fallback:** omit traffic weighting and use road-network accessibility only.

## 5. Unsent data-request template

**Subject:** Academic data request — public EV fast-charging infrastructure on selected Karnataka highway corridors

We are conducting an academic MBA research study assessing public EV fast-charging coverage and accessibility along selected highway corridors in Karnataka.

We request, if publicly shareable or available for academic use, the latest machine-readable station inventory for the relevant corridor sections, including stable station/EVSE/connector identifiers, operator, coordinates, public-access status, charger/connector type, rated power, commissioning status/date and last-updated timestamp.

If available, we would also appreciate historical timestamped availability/outage records and anonymised monthly charging-session and energy-delivery aggregates. We do not require personal, vehicle-registration, payment or other personally identifiable information.

Please clarify the source system, geographic and operator coverage, status definitions, observation/update frequency, historical retention, licence and any restrictions on academic publication. If a dataset or API already exists, a link and data dictionary would be sufficient.

This is a draft only; it has not been sent.

## 6. Feasibility decision for the paper

| Proposed claim/analysis | Data required | Current feasibility |
|---|---|---|
| Map listed public charging infrastructure | BEE snapshot + validated corridor supplement | Feasible after raw file inspection and deduplication. |
| Compare installed vs commissioned OMC records | MHI/PIB annexure | Feasible for those reported OMC sites, subject to checking exact field definitions. |
| Assert that all commissioned sites are currently working | Timestamped operator/app checks or physical inspection | Not feasible from existing bulk datasets. |
| Measure current operational availability | Timestamped status for each EVSE/connector and defined observation window | Not established publicly; operator/API access or manual sampled verification required. |
| Estimate uptime/reliability over a period | Repeated status history and outage/maintenance logs | Not feasible from current inventory; permission-based operator data needed. |
| Estimate actual utilisation | Session/energy data with time period and EVSE IDs | Not feasible from location lists or RTO registrations. |
| Calculate spatial coverage and route gaps | Geocoded station records + validated road network | Core analysis remains feasible. Must label stations as listed/commissioned status as documented, not live-working. |
| Traffic-weight candidate sites | Compatible classified corridor traffic data | Conditional; downloadable segment-level data not verified. |

## 7. Recommended research adjustment

Do not make a full uptime or station reliability study the core project unless a CPO or BESCOM provides historical records.

Instead, add a limited **operational-status validation component**:
- Preserve official inventory status categories.
- Conduct timestamped spot checks for a feasible sample of candidate corridor sites using operator apps/contact details or physical verification.
- Record result as “verified available at check time”, “not available at check time”, “could not verify” or “access/status unclear”.
- Do not generalise a convenience sample into a statewide failure rate.
- Use this validation to show how much the static inventory can and cannot establish.

This makes the paper more practically useful without making it dependent on inaccessible CSMS data.

## 8. Sources checked

1. BEE, EV Public Charging Stations Data till 26 October 2025: https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345
2. India EV Charging Stations API, documentation: https://ev-charging-stations-api.vercel.app/docs — third-party parser of BEE snapshot; explicitly no real-time availability.
3. API status/dataset notes: https://ev-charging-stations-api.vercel.app/status
4. CAG, Report No. 10 of 2026, FAME India Scheme performance audit, Chapter IV and section 6.3.2.3: https://d1jmc0u14z2tmp.cloudfront.net/uploads/download_audit_report/2026/CAG-Report-no.-10-of-2026-English-06a7d48d05c4f65.94316820.pdf
5. Ministry of Power, Guidelines for Installation and Operation of EV Charging Infrastructure 2024, 17 September 2024: https://static.investindia.gov.in/s3fs-public/2024-10/guidelines_for_installation_and_operation_of_electric_vehicle_charging_infrastructure_2024.pdf
6. EV Yatra app listing, BEE: https://play.google.com/store/apps/details?hl=en_IN&id=com.ev.yatra
7. EV Mithra app listing, BESCOM, updated 27 November 2026: https://play.google.com/store/apps/details?id=com.bescom.evmithra
8. BESCOM EV Land Aggregator Portal: https://evkarnataka.bescom.org/EVPCS/EVCharging.jsp
9. IHMCL traffic survey page: https://ihmcl.co.in/traffic-survey-page/
10. Ministry of Heavy Industries corridor-wise parliamentary response, 2 December 2025: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548

**Access date:** 16 December 2026.
