# Source register — updated after Batch 1 (16 December 2026)

Status labels distinguish portal/catalogue verification from raw-file inspection.

| Source | Purpose | Canonical URL | Verified facts | Status / unresolved |
|---|---|---|---|---|
| BEE / Ministry of Power public charging inventory | Public charging infrastructure snapshot | https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345 | Official page lists “EV Public Charging Stations Data till 26th October 2025”, PDF 7.4 MB. BEE page identifies BEE as Central Nodal Agency. | Official listing verified; PDF not downloaded/parsed. Row count, fields, coordinate quality, duplicates, GBA subset and licence need raw inspection. |
| Dataful Karnataka VAHAN-derived registrations | EV adoption by RTO/month | https://dataful.in/datasets/20379/ | Catalogue: 1,094,886 rows, 10 columns, 2014–2026; monthly refresh, updated 2 Dec 2026; granularity year/month/state/RTO; 67 RTOs, 2,037 makers, 30 fuel labels. Schema and sample visible. | Catalogue metadata/sample verified; raw CSV not downloaded. RTO-level only, not ward-level. |
| VAHAN public dashboard | Official cross-check | https://www.analytics.parivahan.gov.in/analytics/publicdashboard/vahan?lang=en | Public dashboard exposes registration period, state, RTO, fuel/emission, maker and vehicle category filters. | Exact reproducible extraction and data download workflow needs testing. |
| CEA EV charging consumption archive | Monthly public charging electricity by utility/DISCOM | https://www.cea.nic.in/reports/dashboardView?headingId=107&lang=en&source=archive&subHeadingId=1003&subSubHeadingId=10015&title=Electric+Vehicle+Charging+Station+%2F+Power+Consumption | Archive lists reports across 2022/23–2026, including monthly 2024–26 reports. | Official archive verified; individual report files not downloaded/parsed. Exact row schema and Karnataka/BESCOM coverage need extraction. |
| CEA Annual Report 2025–26 | Context for reporting completeness | https://www.cea.nic.in/api/dashboardReports/download-pdf/en/f9a0e60c-b7b8-4f0b-97a2-cea144f3a4e9 | Report states data received from 53 major DISCOMs; 1,111.08 MU reported for 1 Apr–31 Dec 2025 and missing utility submissions mean actual total is higher. | Official report statement verified; not station-level data. |
| BESCOM EV consumption | Historical utility-level charging data | https://www.data.opencity.in/dataset/bescom-ev-consumption-data | OpenCity catalogue describes CSV, number of chargers and total units FY2020–21 to FY2022–23; BESCOM jurisdiction includes surrounding areas. Catalogue marks Other (Public Domain). | Dataset page/resource could not be opened; CSV not inspected. Exact geography, schema, units and licence need checking. |
| Karnataka Open Data portal | Additional registration/context datasets | https://data.karnataka.gov.in/ | Portal identified. | Exact matching EV dataset not verified in Batch 1. |

## Access date
All source-page checks above: 16 December 2026.

## Acquisition limitations
The web research interface exposed official pages and Dataful metadata but not stable direct resource URLs for the BEE PDF, Dataful CSV, CEA monthly reports or BESCOM CSV. A direct HTTP download attempt from the execution runtime failed DNS resolution. No raw files were therefore represented as downloaded or inspected.

## Required follow-up
Obtain the actual BEE PDF, VAHAN-derived CSV/Parquet, selected CEA monthly report files and BESCOM CSV in an environment with working download access. Record checksums and run row-level quality checks before using them in analysis.

## Interpretation safeguards
- A listed station is not necessarily commissioned, public-accessible or currently operational.
- A connector is not necessarily a separate site or EVSE.
- Nameplate power is not actual delivered power.
- RTO registrations are not ward-level ownership.
- CEA/DISCOM or BESCOM aggregate electricity is not station-level utilisation.
- Charger inventory divided by registered EVs is not proof of underutilisation or unmet demand.


## Batch 2 spatial/contextual sources (16 December 2026)

| Source | Canonical URL | Verified metadata | Status / unresolved |
|---|---|---|---|
| GBA 369-ward KML | https://data.opencity.in/dataset/gba-wards-delimitation-2025 | Final 369-ward map notified 19 Nov 2025; Dec 2025 KML includes ward-name changes effective 1 Dec 2025. | Catalogue verified; KML not parsed; geometry/CRS/attributes unverified. |
| GBA KML resource | https://data.opencity.in/dataset/863209cb-4ced-4f51-b5c5-156939c50922/resource/dbe57ae6-a72f-426e-917b-e55b3b22a87b | KML, 3.5 MiB, metadata updated 25 Nov 2025, source GBA, Public Domain catalogue licence. | Resource metadata verified; raw file not inspected. |
| GBA notification | https://data.opencity.in/dataset/0e306495-0031-43b9-b7cb-e30ba37ce595/resource/c1417295-c4ba-480b-9d2c-d9ea02e30a60/download/bcc-central-udd-289-bbs-2025-dated-19-11-2025.pdf | Notification UDD 289 BBS 2025 dated 19 Nov 2025; five corporations; delimitation based on 2011 Census. | Search-indexed text verified; local PDF inspection not done. |
| WorldPop India 2025 | https://hub.worldpop.org/geodata/summary?id=73803 | 2025 constrained population, approx 100m GeoTIFF; DOI 10.5258/SOTON/WP00839. | Metadata verified; raster not downloaded. |
| WorldPop API | https://api.worldpop.org/v3/documentation | Polygon-clipped GeoTIFF; 100m/1km; Float32 EPSG:4326; nodata -99999; people per cell. | Docs verified; no API request made. CC BY 4.0: https://www.worldpop.org/faq/. |
| OSM / Geofabrik | https://download.geofabrik.de/asia/india/index.html | Daily India PBF about 1.6 GB; regional extracts available. ODbL. | Download route verified; no extract parsed. Licence: https://www.openstreetmap.org/copyright. |
| BDA RMP 2031 | https://data.opencity.in/dataset/bda-revised-master-plan-2031 | Existing/proposed land-use planning-district PDFs and zoning resources; catalogue updated 27 Nov 2025. | Catalogue verified; maps not georeferenced; licence unspecified. |

All source checks: 16 Dec 2026. See batches/batch-02-spatial-contextual-data.md for limitations and validation protocol.


## Batch 3 standards and operational data sources (16 December 2026)

| Source | Canonical URL | Verified content | Research interpretation / limitation |
|---|---|---|---|
| Ministry of Power final EVCI Guidelines 2024 | https://powermin.gov.in/static/uploads/2025/08/5804f7f17e764f9ba1951183379b8e31.pdf | Issued 17 Sep 2024; defines CPO, CMS, EVCI, EVSE, PCS, OCPP and OCPI; BEE as CNA; SNA role; public display requirements; non-confidential open APIs; annual energy sold per EV charger to national database. | Annual energy reporting does not imply public historical session logs, status histories, fault logs or financial data. |
| OCPP 2.0.1 specification introduction | https://ocpp-spec.org/docs/ocpp_2_0/introduction/intro/ | Defines Charging Station, EVSE, CSMS and open station-to-CSMS protocol; OCPP 2.0.1 supersedes 2.0. | Protocol capability only; CPO implementation/version not established. |
| OCPP 2.0 basic implementation | https://ocpp-spec.org/docs/ocpp_2_0/introduction/basic-implementation/ | Maps basic transaction mechanism to TransactionEvent, availability to StatusNotification and transaction meter values to TransactionEvent. | Informative guide, not evidence every operator uses all messages. |
| OCPP 2.0.1 architecture/device model | https://ocpp-spec.org/docs/category/architecture-and-topology/ | Device model describes Charging Station–EVSE–Connector hierarchy. | Vendor topology and physical connector arrangement must be validated. |
| OCPP 1.6 JSON schemas | https://ocpp-spec.org/schemas/v1.6/ | Schema examples expose StartTransaction, MeterValues, StatusNotification, StopTransaction, timestamps, meter values and status/error fields. | OCPP 1.6 differs from 2.0.1; retain source version and normalize carefully. |
| Open Charge Alliance signed meter values application note | https://openchargealliance.org/wp-content/uploads/2025/02/signed_meter_values-v10.pdf | Version 1.0 dated 10 Feb 2025; describes signed meter values in OCPP 1.6, 2.0.1 and 2.1; explains start/end and intermediate meter value configuration. | Meter sampling/signing depends on hardware/configuration; this is not proof of Indian CPO implementation or Indian legal requirements. |
| EVRoaming Foundation OCPI overview | https://evroaming.org/ocpi/ | Describes CPO–eMSP exchange; location, status, tariff, session, CDR, token, remote command and smart-charging functionality; page lists OCPI 2.3.0 current. | OCPI is not OCPP; actual Indian operator version and public endpoint unknown. |
| EVRoaming Foundation OCPI downloads | https://evroaming.org/ocpi-downloads/ | Lists OCPI 2.2.1 released specification and 2.3.0 resources; OCPI 3.0 described as draft/pending review. | Version status can evolve; confirm the version used by each operator before requesting exports. |

## Batch 3 access date and status
- Source checks: 16 December 2026.
- Technical/data-model review completed.
- No Bengaluru CPO-specific protocol version, CSMS retention policy, API credentials, historical operational feed or data-sharing permission has been verified.
- Detailed system entities, field-level schema, metrics, availability classifications and research implications are documented in batches/batch-03-charging-operations-data-model.md and data_dictionary/batch-03-operational-data-field-matrix.md.


## Karnataka-wide scope evidence (checked 16 December 2026)

| Source | Canonical URL | Evidence relevant to statewide design | Caveats |
|---|---|---|---|
| Government of India, MoRTH, Lok Sabha Starred Question 68, answered 4 Dec 2025 | https://sansad.in/getFile/loksabhaquestions/annex/186/AS68_pClC3j.pdf?source=pqals#page=2 | Official year-wise registered EV totals for Karnataka and Bengaluru district: 2023 152,313 vs 91,128; 2024 177,646 vs 100,150; 2025 through 27 Nov 169,704 vs 91,693. | This table is EV registrations in the named geography; Bengaluru district is not the same as Greater Bengaluru. Registered vehicles are not necessarily active vehicles or public-charging users. |
| Karnataka Clean Mobility Policy 2025–30, Government Order CI 117 SPI 2024(e), 11 Feb 2025; gazette 12 Feb 2025 | https://www.nitiforstates.gov.in/public-assets/Policy/policy_files/Karnataka%20Clean%20Mobility%20Policy%2C%202025-30.pdf | Statewide clean mobility strategy; identifies BESCOM as State Nodal Agency; section 4.3.1 says fast charging/battery swapping infrastructure is to be provided every 50 km on highways between prominent cities, naming Bengaluru–Pune and Bengaluru–Mysuru among examples. | Policy intention is not proof that the 50 km target has been implemented. The policy's own introductory station totals are not perfectly consistent across passages; do not use these totals without resolving definitions/reference dates. |
| Karnataka Legislative Council reply, LCQ-732, 21 Feb 2024, Annexure 3 | https://kla.kar.nic.in/council/Replies/unstarred/21022024/usq732%2821022024%29.pdf#page=7 | Includes a district-wise Karnataka public charging-station and connector count table, plus RTO/vehicle category registration tables elsewhere in the same document. | Dated snapshot; distinguish stations from connectors; historical geography/definition. The reply also contains an older State Nodal Agency statement that must be reconciled with the 2025 policy naming BESCOM. |
| Karnataka VAHAN-derived registration dataset, Dataful | https://dataful.in/datasets/21121/ | 84,829 records, 10 columns, monthly/year/RTO/manufacturer/fuel classification; catalogue states 2014–2026 and updated 2 Dec 2026. | Aggregated dataset metadata and schema lead; actual raw-file inspection outstanding. "Electric and Hybrid" classification includes multiple fuel labels; isolate BEV/PHEV/other technologies explicitly. |
| MoRTH VAHAN public dashboard | https://www.analytics.parivahan.gov.in/analytics/publicdashboard/vahan?lang=en | State, RTO, vehicle maker, fuel/emission and vehicle category filters. | Extraction method, active vehicle definitions and reporting coverage need validation. |

## Scope interpretation
The statewide case is supported by official state-level EV registration totals, an older official district-wise charging-station/connectors table, a current state clean-mobility policy with intercity corridor intent, and an RTO/month VAHAN-derived dataset. This is a stronger basis for statewide research than the earlier Greater Bengaluru-only assumption.

However:
- Karnataka-wide scope does not prove actual intercity charging demand. Origin-destination/traffic/charging-session data or a transparent travel-demand proxy is needed.
- EV vehicle range varies by vehicle category/model, battery size, load, terrain, speed, weather, degradation and charging availability. Do not assume every EV can or cannot traverse a corridor based on one nominal range.
- District/RTO registration counts, point-level charger locations, city boundaries and highway-route geometry have different spatial units. Keep them analytically separate until a defensible network or areal aggregation is specified.
- Statewide public infrastructure inventory can support distribution and accessibility analysis, but not actual utilisation or station profitability without operational records.


## Selected Karnataka highway-corridor research sources (checked 16 December 2026)

| Source | Canonical URL | Verified content | Intended use / limitation |
|---|---|---|---|
| Ministry of Heavy Industries / PIB, Lok Sabha Unstarred Question 396, answered 2 Dec 2025 | https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548 | Provides OMC-reported corridor-wise numbers and location-wise annexure for Bengaluru–Chennai Expressway, Bengaluru–Hyderabad NH-44, Bengaluru–Mysuru NH-275 and Bengaluru–Pune NH-48. The table reports 149 in the “Installed” column and 87 in the “Commissioned” column (236 total). The answer states no comprehensive highway-readiness assessment had been carried out and corridor-wise data were not centrally available. | High-value corridor-specific supplement and cross-check for OMC records. Not a complete inventory of all public/private CPOs. Interpret Installed and Commissioned as separate reported statuses; do not count both as interchangeable operational sites. Retain only station records in Karnataka portions for the core scope. |
| Karnataka Clean Mobility Policy 2025–30, section 4.3.1 | https://www.nitiforstates.gov.in/public-assets/Policy/policy_files/Karnataka%20Clean%20Mobility%20Policy%2C%202025-30.pdf | Says fast-charging station / battery-swapping infrastructure will be provided every 50 km on highways between prominent cities, with Bengaluru–Pune and Bengaluru–Mysuru given as examples. | Policy intention / comparison benchmark, not proof of implementation. Do not represent 50 km as measured current spacing or as a universal vehicle range. |
| IHMCL Traffic Survey / ATCC information | https://ihmcl.co.in/traffic-survey-page/ | Describes MoRTH/IHMCL highway traffic surveys using Automatic Traffic Counter and Classifier systems, including vehicle-class counting and the planning use of truck volumes/freight movement. | Establishes the existence and purpose of classified traffic surveys, not that a downloadable dataset for the selected Karnataka corridor segments is publicly accessible. Treat traffic-weighted modelling as conditional until actual data, dates, locations and classes are verified. |
| BEE public EV charging station inventory | https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345 | Official public-station inventory page lists a snapshot labelled 26 Oct 2025. | Primary base inventory candidate. Underlying PDF still requires download, parsing, deduplication and field validation; it is not a current live operational feed. |
| OSM / Geofabrik India road extract | https://download.geofabrik.de/asia/india/index.html | Public PBF extracts and OSM road/POI data available; ODbL conditions apply. | Route-network geometry and candidate roadside nodes. Validate completeness, road classes, route alignment and station snapping; OSM is not an official highway chainage register. |

## Data integration decision

Use one primary source per variable. BEE is the primary charging-location inventory; the MHI/PIB annexure is a focused OMC corridor supplement and cross-check, not an additional count to simply add to BEE totals. Reconcile duplicate sites using operator, site name, coordinates, address and status; preserve provenance and unresolved differences. Use OSM as the routable network unless official alignment data are obtained and validated.

IHMCL ATCC traffic data would materially strengthen traffic-weighted prioritisation, but the public IHMCL page only verifies the survey programme and vehicle-class counting capability. A usable downloadable corridor-level count file has not yet been verified. Therefore, the base research design must remain a spatial coverage/accessibility study and may add traffic weighting only if compatible traffic counts are obtained.

VAHAN/RTO registration data should remain contextual state/RTO adoption evidence. It must not be represented as route-level origin-destination traffic or corridor EV demand.


## Batch 4 — Operational status and access evidence (checked 16 December 2026)

| Source | Canonical URL | Verified evidence | Limitation / use |
|---|---|---|---|
| CAG Report No. 10 of 2026, FAME India performance audit | https://d1jmc0u14z2tmp.cloudfront.net/uploads/download_audit_report/2026/CAG-Report-no.-10-of-2026-English-06a7d48d05c4f65.94316820.pdf | Chapter IV reports joint physical inspections of 104 FAME-funded stations/chargers (Feb–Jul 2023): 38 not powered/could not be switched on (36.54%); 20 chargers removed/not traceable as detailed in the table (19.23%); 89 CMS non-functional (85.58%). The sample's utilisation table records no vehicle charged at 43 REIL and 6 BHEL sites, removed chargers at 19 REIL sites, missing vehicle-charge information at 10 REIL sites, and charging recorded at 14 BHEL and 12 EESL sites. Section 6.3.2.3 says BEE/EV Yatra lacked real-time status in the audited database; CAG records BEE's April 2024 reply that features were not fully functional and CPO reporting was not mandated then. | Strong national evidence that listed/commissioned is not the same as functional. Selected FAME sample, not random, not Karnataka-specific, inspections are historical; do not apply percentages to our corridors. CAG records subsequent MoP response and open API provisions; current complete live-feed availability remains unverified. |
| India EV Charging Stations API (third-party BEE parser) | https://ev-charging-stations-api.vercel.app/docs | Searchable JSON API built from BEE inventory snapshot till 26 Oct 2025; filters by state, district, operator, connector, vehicle, current and gun power. | Explicitly not real-time availability, prices, booking or opening-hours feed; same BEE source, not an independent inventory. Preserve BEE attribution and do not call official BEE API. |
| API data status and notes | https://ev-charging-stations-api.vercel.app/status | Dataset status says BEE snapshot till 26 Oct 2025; lists 29,184 stations and 39,640 chargers as parser counts and says real-time availability is not in source. | Third-party parsed counts, not raw independent BEE validation. |
| EV Yatra app listing (BEE) | https://play.google.com/store/apps/details?hl=en_IN&id=com.ev.yatra | App description advertises station location, charger type, availability, tariffs, service fee and booking functions. | App description is not evidence that a complete live feed/API is accessible. Read alongside CAG audit findings; current app functionality needs direct spot check. |
| EV Mithra app listing (BESCOM) | https://play.google.com/store/apps/details?id=com.bescom.evmithra | BESCOM consumer app says users across Karnataka can locate, charge and pay at BESCOM chargers; listing updated 27 Nov 2026. | Consumer app, not a published historical station-status data export; covers BESCOM chargers, not all CPOs. |
| BESCOM EV Land Aggregator Portal | https://evkarnataka.bescom.org/EVPCS/EVCharging.jsp | BESCOM describes its role as facilitative, connecting landowners and prospective CPOs; portal disclaims responsibility for establishment, operation and maintenance. Provides proposed highway fast-charging layouts. | Not a live inventory or O&M performance feed. Distinguish BESCOM's State Nodal Agency role from this portal's limited facilitation role. |
| Ministry of Power EVCI Guidelines 2024 | https://static.investindia.gov.in/s3fs-public/2024-10/guidelines_for_installation_and_operation_of_electric_vehicle_charging_infrastructure_2024.pdf | Final guidelines issued 17 Sep 2024; apply to highways/expressways; call for BEE national database and open APIs for non-confidential information, and encourage open communication protocols. | Regulatory/API provision does not prove a complete public API, full CPO coverage or historical uptime feed currently exists. |

## Operational-data access conclusion

No publicly downloadable, complete, timestamped station/EVSE status history or uptime dataset for the selected Karnataka corridors has been verified. BEE is a dated directory snapshot; the MHI corridor annexure provides installed/commissioned categories; EV Mithra and EV Yatra are consumer-facing app routes, not verified bulk historical feeds. CAG Report No. 10 of 2026 provides important historical evidence of operational/commissioning problems but its sample cannot be extrapolated to Karnataka highway stations.

A core coverage/accessibility paper remains feasible without private operational records. Use a carefully timestamped manual/app verification sample only as a supplementary spot-check, not as a statewide uptime estimate. Historical uptime/utilisation claims require CPO/CSMS status, outage, session or energy records.


## Operational status and availability sources (checked 16 December 2026)

| Source | URL | Status field / evidence | Granularity and caveat |
|---|---|---|---|
| MHI / Rajya Sabha Unstarred Question 3910, answered 27 Mar 2026 | https://www.heavyindustries.gov.in/sites/default/files/2026-03/rsauq3910.pdf#page=3 | OMC-reported installed and operationalised EVPCS as at 1 Mar 2026. Karnataka: 2,400 installed over five years; 2,039 operational. | State/year aggregate. Not station-wise or highway-specific; excludes non-OMC private CPOs from this reported series. The 361 numerical difference is not confirmed broken equipment. MHI states it does not centrally maintain Tier-2/Tier-3 and national-highway location data. |
| MHI / PIB Lok Sabha Unstarred Question 396, answered 2 Dec 2025 | https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548 | Corridor-wise OMC summary and location-wise annexure; 149 in Installed and 87 in Commissioned columns across four corridors (236 records). Annexure includes operator, corridor, retail outlet, latitude, longitude and status. | Point-level OMC supplement, not complete public/private inventory. Commissioned is not live current availability. |
| MoP Guidelines for Installation and Operation of EV Charging Infrastructure-2024, 17 Sep 2024 | https://www.beeindia.gov.in/WriteReadData/L45218/2841453721548450.pdf | Public station real-time information to include available charger count; BEE national database; non-confidential open API provision; CPOs share annual energy sold per EV charger. | Regulatory intent and reporting provision; no public historical session/uptime dataset identified in this source. |
| EV Yatra / BEE | https://apps.apple.com/in/app/ev-yatra/id6444300652 ; https://beeindia.gov.in/WriteReadData/L45218/9263057796208091.pdf#page=87 | BEE app documentation describes real-time connector availability, station type, tariff and location for users. | Potential point-in-time status observation source. Researcher-facing bulk API/export and historical status archive not verified. |
| Open Charge Map API | https://www.openchargemap.org/develop/api | API has status fields for charging sites/equipment. | Secondary crowdsourced record. OCM FAQ says equipment status is not live; do not treat as real-time or uptime evidence. FAQ: https://community.openchargemap.org/t/frequently-asked-questions-faq/221. |

See batches/operational-status-data-audit.md for interpretation rules and status-verification method.


## ISA baseline operational-status evidence (checked 16 December 2026)

| Source | URL | Evidence | Correct interpretation |
|---|---|---|---|
| CAG of India, Report No. 10 of 2026, FAME India Scheme performance audit | https://d1jmc0u14z2tmp.cloudfront.net/uploads/download_audit_report/2026/CAG-Report-no.-10-of-2026-English-06a7d48d05c4f65.94316820.pdf | Para 4.5.3 reports joint inspection of 104 charging stations/chargers during Feb–Jul 2023, with issues including chargers unpowered, removed, damaged, or staff unfamiliar with charging procedure. Para 6.3.2.3 reports EV Yatra did not show real-time charger status during the audited period. | Historical FAME audit evidence; not a present-day audit of the four selected highway corridors or all public CPOs. Audit scope covers Mar 2015–Mar 2024. |
| CAG Report No. 10 of 2026, para 6.3.2.3 | Same as above | BEE replied in Apr 2024 that app features were not fully functional due to filtering/security protocols and CPO reporting was not mandatory then. The Ministry replied in Feb 2025 that Sep 2024 guidelines introduced non-confidential open API provisions and OMC stations had been onboarded. CAG acknowledged changes but said real-time information for all public chargers would still add value. | Preserve chronology; do not present the earlier gap as a confirmed current gap without re-testing. |
| BEE PMU procurement specification, GeM Bid GEM/2024/B/5033458, dated 10 Jun 2024 | https://beeindia.gov.in/en/file/7313/download | EV Yatra portal specification says it should share API/OCPI for real-time charger status, session-wise daily energy sales per charger, monthly metered energy and downtime incidences. | Specifies intended portal capability and required integration; does not prove current endpoint availability, data coverage, authentication rights or research access. |
| BEE EV Yatra portal | https://evyatra.beeindia.gov.in/ | BEE official page links EV Yatra portal; BEE material describes API integration for CPO data. | Portal existence does not establish public access to all live status or historical operational fields. Test actual route/API, documentation, coverage and response timestamps. |

Further sources:
- CAG charging-infrastructure findings: Report No. 10 of 2026, paras 4.5.3, 6.3.2.3; printed pages 45 and 61.
- BEE procurement spec: EV Yatra Portal, Website & Application, printed page 7.
- Karnataka policy: section 4.3.1, printed page 18.


## Batch 5 literature and research-gap audit (16 December 2026)

A targeted literature audit was completed. The detailed annotated synthesis, search scope/limits, candidate gap assessment and bibliography are in `literature/batch-05-literature-and-gap-audit.md`.

Key verified additions:
- Highway range-coverage and corridor placement are established internationally: Yılmaz & Yagmahan (2022), DOI 10.1002/er.7268; Skaloumpakas et al. (2022), DOI 10.3390/en15249445; Liu et al. (2022), DOI 10.3390/su14074213; Gulbahar et al. (2023), DOI 10.3390/su152416716; Zeng et al. (2024), DOI 10.1016/j.trc.2023.104459; Gönül et al. (2024), DOI 10.1016/j.rser.2024.114455; Jovanovic et al. (2026), DOI 10.1155/er/9945830.
- Indian siting literature already includes urban GIS/MCDM and broader spatial deployment: Kalakanti & Rao (2022), Roy et al. (2025), Rashmitha et al. (online 2026 metadata to verify), Panwar & Sinha (2026); Kerala energy-justice work by Sajith & Aswani (2026).
- Government corridor precedents include PSA zero-emission truck corridor work (2025) and RE-Charge Ready Reckoner (Oct 2026) for Chennai–Bengaluru / Solapur–Vijayapura. These concern freight, not the ISA's passenger-car scope.
- Gap conclusion is provisional: no matching peer-reviewed empirical audit was identified in this targeted search that reconciles dated national and corridor-specific records for passenger-car public fast-charging route coverage on selected Karnataka highway segments. No global-first or algorithmic novelty claim is supported.
- ISA baseline unchanged. Full database searching, citation chaining and some subscription full-text checks remain for final paper quality assurance.

Primary publisher/government links are embedded in the batch-05 deliverable.


## Batch 6 — Analytical-design sources (checked 16 December 2026)

| Source | Canonical URL | Verified content | Intended use / limitation |
|---|---|---|---|
| Ministry of Power, Government of India. (17 Sep 2024). EV Charging Infrastructure Guidelines 2024 | https://www.powermin.gov.in/static/uploads/2025/07/0778e46ab2a12de26bf3d9f2239db9c1.pdf | Final guidelines apply to public, semi-public and private charging infrastructure, including highways and expressways; include national deployment guidance. | Use to define policy/technical context and document fast-charging eligibility. Do not merge its different spacing provisions into Karnataka's separate 50 km policy benchmark. |
| Geofabrik India OSM extract | https://download.geofabrik.de/asia/india/index.html | Public India PBF listed at approximately 1.6 GB; extract catalogue is updated frequently. | Source lead only. No raw PBF downloaded or inspected in Batch 6; route connectivity, class, completeness and station snapping remain unverified. |
| OpenStreetMap Foundation — Copyright and License | https://www.openstreetmap.org/copyright | OSM data is licensed under ODbL; attribution is required and database share-alike obligations may apply. | Preserve extract date and attribution; assess obligations before distributing derived databases. |
| MoRTH / Lok Sabha, Unstarred Question 3336 annexure (20 Mar 2025) | https://sansad.in/getFile/loksabhaquestions/annex/184/AU3336_w2BCT4.pdf?source=pqals | Government annexure lists examples of passenger-car models, published ranges, charging protocols and charging times, including CCS-II examples. | Secondary compilation for discovery only; cross-check model/variant, current range, connector and DC power with OEM source before scenario use. |
| Hyundai Motor India — CRETA Electric specifications | https://www.hyundai.com/in/en/find-a-car/creta-electric/specification | Official specifications distinguish battery variants, MIDC range and CCS2 charging standard. | Example of an OEM source structure; not a real-world highway usable-range guarantee. No final vehicle scenario set selected yet. |
| IHMCL — Traffic Survey / ATCC | https://ihmcl.co.in/traffic-survey-page/ | Describes automatic traffic counter/classifier survey programme and vehicle-class counting. | Confirms programme capability, not public availability of a corridor-matched raw dataset. Traffic-weighted extension remains conditional. |
| MHI / PIB, Lok Sabha Unstarred Question 396 (2 Dec 2025) | https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548 | OMC-specific installed/commissioned counts and location-wise corridor annexure for four Bengaluru-linked corridors. | Primary corridor supplement/cross-check; not a complete public/private inventory or live status feed. |
| Karnataka Clean Mobility Policy 2025–30, §4.3.1 | https://peak-files.estonetech.in/peak-data-files/Karnataka%20Clean%20Mobility%20Policy%202025.pdf | States policy intention for fast charging/battery swapping every 50 km on highways between prominent cities. | Policy benchmark only; not proof of implementation or universal engineering/range threshold. |

## Batch 6 source and validation status
- Web source checks: 16 December 2026.
- Analytical design, variable-to-source/method/output mapping, corridor screening gates, route-network workflow, vehicle-range scenario rules, candidate-zone screening and core/conditional model comparison are documented in methodology/batch-06-analytical-design-feasibility.md.
- No raw BEE file or OSM PBF was downloaded or inspected in this batch. No raw row counts, missingness, duplicates, coordinate/CRS quality, route connectivity, snapping rate or final corridor subset are claimed.
- Raw-file and GIS execution remain deferred to the outstanding Batch 1/2 validation gates. The core spatial design is feasible in principle; actual route-level results remain unverified.


## Batch 7 — Problem, objectives and hypotheses (checked 16 December 2026)

| Source | Canonical URL | Verified use in Batch 7 | Status / limitation |
|---|---|---|---|
| Government of Karnataka, Karnataka Clean Mobility Policy 2025–30, §4.3.1 | https://www.nitiforstates.gov.in/public-assets/Policy/policy_files/Karnataka%20Clean%20Mobility%20Policy%2C%202025-30.pdf | Policy says fast charging/battery swapping infrastructure will be provided every 50 km on highways between prominent cities, explicitly naming Bengaluru–Pune and Bengaluru–Mysuru. | Policy intention, not implementation evidence or a universal engineering threshold. Official policy copy surfaced through NITI for States. |
| BEE / Ministry of Power EV charging page | https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345 | Current official page lists the EV Public Charging Stations data snapshot dated 26 October 2025 and charging-infrastructure guidelines. | Page-level verification only; raw BEE inventory PDF still not downloaded/parsed. |
| MHI / PIB, Lok Sabha answer, PRID 2197548 | https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548 | Source for 2 December 2025 OMC-specific corridor records and the distinction between installed and commissioned. | OMC-only records; not the complete public/private market or current live status. |
| CAG of India, Report No. 10 of 2026 | https://d1jmc0u14z2tmp.cloudfront.net/uploads/download_audit_report/2026/CAG-Report-no.-10-of-2026-English-06a7d48d05c4f65.94316820.pdf | Historical audit context for why implementation and availability status should not be inferred from directory listing. | Audit inspection period and scope are historical; not a current corridor-wide sample. |
| Ministry of Power, EV Charging Infrastructure Guidelines 2024 | https://www.powermin.gov.in/static/uploads/2025/07/0778e46ab2a12de26bf3d9f2239db9c1.pdf | Regulatory/technical context for public charging infrastructure and reporting. | Guidelines do not prove that specific station records are current or accessible. |

Batch 7 deliverable: viva/batch-07-problem-objectives-hypotheses.md. The locked ISA baseline was read and left unchanged. Hypotheses are conditional propositions; no result is claimed before raw inventory and route validation.


## Batch 8 — viva package source refresh (16 December 2026)

| Source | Canonical URL | Newly checked information | Interpretation / limitation |
|---|---|---|---|
| Karnataka Clean Mobility Policy 2025–30, §4.3.1 | https://www.nitiforstates.gov.in/public-assets/Policy/policy_files/Karnataka%20Clean%20Mobility%20Policy%2C%202025-30.pdf | Official policy text reiterates the 50 km highway fast-charging/battery-swapping intention and names Bengaluru–Pune and Bengaluru–Mysuru. | Policy intention only; not evidence of implementation or a universal range/engineering standard. |
| MHI / PIB, PRID 2246042, 27 Mar 2026 | https://www.pib.gov.in/PressReleasePage.aspx?PRID=2246042 | MHI says national-highway and Tier-2/Tier-3 EVPCS location data are not centrally maintained; OMC state/year installed and operationalised aggregates are reported separately. | Reinforces that statewide OMC totals cannot be allocated to selected corridors or treated as complete all-CPO inventory. |
| MHI / PIB, PRID 2260199, 12 May 2026 | https://www.pib.gov.in/PressReleasePage.aspx?PRID=2260199 | Announcement of proposals involving 1,243 EV chargers in Karnataka with ₹123.26 crore approval under PM E-DRIVE. | Approval/proposal is not evidence of installation, commissioning or route-level location; do not add to existing station inventory. |
| Lok Sabha answer / BHEL dashboard statement, 2026 | https://sansad.in/getFile/lsapps/loksabhaquestions/annex/188/AS227_yiHHnC.pdf | Answer reports 6,805 Karnataka public charging stations in the BHEL dashboard as at 31 Mar 2026 and PM E-DRIVE approval for 1,571 chargers in Karnataka as at 22 Jul 2026. | Statewide/dashboard-level context only; definitions, unit of observation and corridor location must be checked before any comparison. Not a raw station file. |
| BESCOM PM E-DRIVE portal | https://evkarnataka.bescom.org/EVPMCD/ | Current portal describes application, verification and station-data upload workflow for proposed public charging stations; page showed an application closing date of 17 Dec 2026. | Application portal, not an operational station inventory. Do not interpret applications or uploads as commissioned/working chargers. |
| Karnataka Economic Survey 2025–26 (secondary hosted PDF) | https://data.opencity.in/dataset/699b7b8d-3813-4e44-8d70-cfdf1414ee85/resource/ee584e22-2c78-4a54-9054-74db776a9a53/download/economic_survey_2025-26_english_finalmpdf_1772796504.pdf | Search-indexed text states BESCOM installed 100 AC and 26 DC chargers at 70 locations within Greater Bengaluru and says a highway rollout plan had been initiated. | Urban BESCOM count is not a corridor inventory. Survey text is contextual and needs primary-document page verification before detailed citation in a final paper. |

### Batch 8 evidence boundary
- These updates are contextual source refreshes only. None replaces the BEE primary inventory or validates raw station rows, corridor route alignment, current station status or traffic counts.
- The 2026 PM E-DRIVE approvals and BHEL dashboard totals must not be added to BEE or MHI counts without record-level reconciliation of definitions, dates, geography and observation units.
- Batch 8 viva-ready package: `viva/batch-08-viva-ready-research-package.md`.


## Batch 1 raw-file re-attempt (16 December 2026)

- BEE E-Mobility page rechecked on 16 December 2026; page footer says last updated 4 December 2026, but the listed station file remains the 7.4 MB PDF snapshot dated 26 October 2025. The rendered page did not expose a stable direct PDF URL. Runtime HTTP retrieval failed at DNS resolution; the PDF was not downloaded or inspected.
- Dataful VAHAN catalogue still exposes 1,094,886 rows, 10 columns, 2014–2026 and a 2 December 2026 catalogue update, but the raw payload was not retrieved.
- CEA EVCS/PCI archive currently lists reports through June 2026 on its EV Power Consumption Report page. Archive listing only; no report file parsed.
- OpenCity BESCOM resource metadata identifies a 356-byte CSV resource updated 25 November 2025 with year columns 2022-23, 2021-22 and 2020-21. Direct CSV retrieval failed in the available browser/runtime; metadata size is not treated as raw-file inspection.
- Raw-file acceptance remains open for Batch 1. No row counts, null rates, duplicate counts, coordinate/CRS statistics, checksums or exact Karnataka corridor subsets are claimed.

Current links rechecked: BEE https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345 ; Dataful https://dataful.in/datasets/20379/ ; CEA https://cea.nic.in/reports/dashboardView?headingId=107&lang=en&subHeadingId=1003&subSubHeadingId=10104&title=EV+Power+Consumption+Report ; BESCOM resource https://newdata.opencity.in/dataset/aab2a915-a070-4a7d-9f0f-c51f9ea5d14f/resource/78235264-59f1-4015-b55b-7c226a315e20/download/8cb4af72-c462-4a93-84b7-6fa48098b6cc.csv .


## Batch 1 uploaded raw-file inspection — 17 December 2026

### BEE / Ministry of Power public charging inventory — raw file inspected
- Official listing: https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345
- Official snapshot label: 26 Oct 2025; supplied PDF 1,159 pages; BEE/Karnataka section pages 304–594 inclusive.
- User-supplied PDF size: 7,942,286 bytes; SHA-256 `f519218fa96a04f57b3c56e919a8045133e7df1307a77710cca0076ab25b6882`.
- Extracted Karnataka section: 8,228 table rows; 12 source columns + `pdf_page`; 0 missing values in extracted fields.
- Duplicate diagnostics: 1,825 exact duplicate row copies across the 13 extracted fields; CPO + normalized location + coordinates produces 6,132 distinct provisional keys, 437 repeated groups and 2,096 excess rows. This is not a verified physical-site count.
- Coordinate diagnostics: 10 rows fail broad Karnataka plausibility bounds. Six have latitude = longitude; two OLA entries have 7.x longitude values (one duplicated); one BPCL CHELUR record has 30.12, 96.12. Do not auto-correct.
- Preliminary CCS-II/CCS/Combo/CHAdeMO screen: 737 records / 506 provisional location keys. This does not yet establish fast-charging rating, because rating units are not stated in the source table header.
- CRS not explicitly declared. No licence for this exact PDF is shown on the listing page; verify before public redistribution.

### MHI / Lok Sabha answer No. 396 — raw file inspected
- Official source: https://sansad.in/getFile/lsapps/loksabhaquestions/annex/186/AU396_LRFGM0.pdf?source=lsapps
- Answer date: 2 Dec 2025; 20-page PDF; location-wise annexure pages 3–20.
- User-supplied PDF size: 565,673 bytes; SHA-256 `ecc81787807b8aec22272509e74833dc9790e15b34d544b708657facd7accab7`.
- Extracted annexure: 236 records; no missing coordinate or reported-status values. Totals: 149 Installed, 87 Commissioned.
- Corridor/status reconciliation: NH-48 109 (60/49); NH-44 64 (41/23); NH-275 33 (22/11); Bengaluru–Chennai Expressway 30 (26/4), installed/commissioned respectively.
- Six duplicate-review outlet groups. The corridor annexure is OMC-specific and includes locations outside Karnataka.
- No CRS or source-specific reuse licence was stated in the PDF.

### Reuse note
The Government Open Data Licence–India (https://data.gov.in/Godl) supports redistribution of datasets offered under that licence with attribution. The exact BEE and parliamentary files reviewed here did not identify a source-specific licence. Accordingly, the public repository records links, hashes and QA results but does not mirror the PDFs or row-level extracts. This is a cautious repository decision; it does not imply the files are restricted.

Other source files (VAHAN-derived registrations, CEA monthly reports and BESCOM aggregate consumption) remain at catalogue level and have not been row-level inspected.
