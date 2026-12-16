# Operational-status data audit: Are listed EV chargers actually working?

**Checked:** 16 December 2026  
**Purpose:** Establish exactly what existing sources can and cannot tell us about charger operation.

## 1. Bottom line

We did **not** previously have a raw, site-level dataset showing whether each charger on the selected Karnataka highways was working, unavailable or down over time.

The earlier Batch 3 work created an operational data model: it identified the OCPP/OCPI messages and backend fields that could contain charger status, charging sessions, meter values, faults and maintenance events. That was a schema/access investigation, not an acquired CPO operations dataset. No CPO's historic CSMS logs, OCPI feed, uptime history or session-level records had been verified as accessible.

A new official source found in this audit adds a limited operational indicator: the Ministry of Heavy Industries reported that, as of 1 March 2026, OMCs had 2,400 EV public charging stations installed in Karnataka over five years and 2,039 operational. This is state-level OMC aggregate data, not a station-wise status file and not a measure of uptime. The difference of 361 must **not** automatically be described as 361 broken chargers: the parliamentary answer does not explain the reason for the gap between cumulative installed and operationalised totals, and it excludes privately operated CPOs from the cited OMC series.

## 2. What the sources actually provide

| Source | Status information | Granularity | What it can support | What it cannot support |
|---|---|---|---|---|
| MHI / Rajya Sabha Unstarred Question 3910, answered 27 Mar 2026 | OMCs' installed and operationalised totals as at 1 Mar 2026 | State/year aggregate | Karnataka context: 2,400 installed over five years; 2,039 operational | Cannot identify which locations are operational, reasons for gap, present availability, uptime or private CPO status. |
| MHI / Lok Sabha Unstarred Question 396, answered 2 Dec 2025 | Corridor annexure has 236 OMC site records across four Bengaluru corridors; 149 in Installed column and 87 in Commissioned column | Location-wise OMC list and corridor summary | Match listed OMC sites with BEE and road-network data; distinguish installed from commissioned in the source's own terminology | Commissioned is not proof the charger is working at the time a driver arrives; no historical uptime or live availability series. This is not all CPOs. |
| BEE public charging inventory, snapshot labelled 26 Oct 2025 | Static public charging-location inventory; the published file requires raw inspection | Listed public locations / charger records | Base location and charger-type/power inventory after raw-file validation | Not a live telemetry feed. No current site-by-site uptime history has been identified from this static release. |
| EV Yatra / BEE user-facing information | BEE and government descriptions say the app exposes real-time charger/connector availability information to EV users | User-facing station/connector snapshot | Potential source for timestamped current-availability observations; investigate access to the app and any public API | A user-facing live view does not automatically mean that a researcher can download a bulk feed or historical time-series. No reusable status-history export/API has yet been verified. |
| MoP Guidelines for Installation and Operation of EV Charging Infrastructure-2024, 17 Sep 2024 | Public stations should display real-time information including number of available chargers; BEE national database has non-confidential open-API provisions; CPOs share annual energy sold per EV charger | Regulatory framework and specified aggregate energy reporting | Establishes the intended information environment and an annual energy-sharing field | It does not, by itself, give researchers a historical session-by-session uptime dataset or prove that a public live-status API is available for bulk download. |
| Open Charge Map (OCM) API | Site/equipment status field can say operational/non-operational | Crowdsourced/third-party record | Secondary cross-check and candidate for station record matching | OCM's own FAQ says equipment status is not live and may reflect the last user/editor update; not suitable as verified uptime or live operating state. |
| OCPP / OCPI operator systems | Depending on implementation, can carry EVSE status, transaction events, meter values and sessions | CPO backend / network integration | Technical route to request operational records from participating CPOs | Protocol capability is not data access. Operator version, retention, feed exposure and consent are unknown. |

## 3. Verified official figures

### Karnataka OMC aggregate status — 1 March 2026

The Ministry's annexure reports:
- Total EV public charging stations installed in the last five years: **2,400**.
- Total EV public charging stations operational: **2,039**.
- Difference between these figures: **361**.
- Operational-to-installed proportion: approximately **85.0%**.

The figures are reported by Oil Marketing Companies (OMCs), not every private CPO in Karnataka. The 361 difference is only an arithmetic gap between two categories in the annexure; it is not a verified fault count or proof that every one of those stations is defective.

Source: Ministry of Heavy Industries, Rajya Sabha Unstarred Question No. 3910, answered 27 March 2026; annexure status date 1 March 2026.  
https://www.heavyindustries.gov.in/sites/default/files/2026-03/rsauq3910.pdf#page=3  
PIB page: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2246042

The same answer says that MHI does not centrally maintain EVPCS data for Tier-2/Tier-3 cities and along national highways, and that it had not carried out an assessment of charging infrastructure adequacy vis-à-vis registered EVs. Therefore, this aggregate OMC status count cannot be broken down to the selected corridor sections without another source.

### Four Bengaluru-linked corridors — 2 December 2025

| Corridor | Installed | Commissioned | Total reported OMC records |
|---|---:|---:|---:|
| Bengaluru–Chennai Expressway | 26 | 4 | 30 |
| Bengaluru–Hyderabad (NH-44) | 41 | 23 | 64 |
| Bengaluru–Mysuru (NH-275) | 22 | 11 | 33 |
| Bengaluru–Pune (NH-48) | 60 | 49 | 109 |
| **Total** | **149** | **87** | **236** |

Source: Ministry of Heavy Industries, Lok Sabha Unstarred Question No. 396, answered 2 December 2025. The location-wise annexure contains operator, retail outlet, corridor, latitude, longitude and a status field.  
https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548

This is more useful for our spatial study than a state aggregate, but its status is a government-reported category at the time of the response. Do not call the 87 “currently working” without a newer live or field check.

## 4. EV Yatra and public status options

BEE's EV Yatra has been described in official BEE/GoI material as providing users with real-time charger availability, charger types, tariffs and location information. The Ministry of Power's 2024 guidelines state that public stations should display real-time information such as the number of available EV chargers, and that BEE's open APIs are restricted to non-confidential data.

This makes EV Yatra the first source to investigate for timestamped status. However, as of this audit:
- A live user-facing availability feature is documented.
- A public bulk-download endpoint or historical status API suitable for research has **not** been verified.
- The guidelines' annual energy-sold reporting requirement is not equivalent to uptime monitoring.
- App availability labels may be transient and should be recorded with timestamp, charger/connector identity and source.

Sources:
- MoP Guidelines for Installation and Operation of Electric Vehicle Charging Infrastructure-2024, 17 Sep 2024: https://www.beeindia.gov.in/WriteReadData/L45218/2841453721548450.pdf
- BEE/India EV Digest description of EV Yatra: https://beeindia.gov.in/WriteReadData/L45218/9263057796208091.pdf#page=87
- EV Yatra App Store listing by BEE: https://apps.apple.com/in/app/ev-yatra/id6444300652

## 5. What about Open Charge Map?

Open Charge Map exposes a status field and API, but its FAQ explicitly says equipment status is not live and does not guarantee the charger is not already in use. Its status may reflect the latest user/editor entry. Therefore:
- It can supplement station discovery and record matching.
- It can be used as a secondary reported-status field with source date.
- It must not be treated as proof that a charger is working now or as a measure of uptime.

Sources:
- API documentation: https://www.openchargemap.org/develop/api
- OCM FAQ on live status: https://community.openchargemap.org/t/frequently-asked-questions-faq/221

## 6. Proposed operational-status method for our paper

Do not make the whole study depend on a closed operator database. Use a tiered verification approach:

1. **Listed:** present in BEE / operator / government inventory.
2. **Installed:** installation reported by the source.
3. **Commissioned / operationalised:** source explicitly reports this status, retaining the publisher's terminology.
4. **App-reported available/unavailable:** timestamped EV Yatra or CPO app/API observation for a named EVSE/connector, if accessible.
5. **Field-verified working / not working:** observed during a documented visit/test or confirmed by operator at a timestamp. A site visit may only verify the sample and time checked.
6. **Uptime/reliability over a period:** requires repeated status logs or operator records with sufficient time resolution. A one-time app screenshot or site visit cannot establish uptime.

For a feasible MBA project:
- Build the base station/corridor inventory.
- Match MHI corridor OMC records and BEE records, retaining source lineage.
- Try to obtain timestamped EV Yatra/CPO availability for selected sites.
- If app/API data cannot be exported, conduct a small, transparent spot-check of a sample of accessible highway sites or use documented telephone confirmations. Do not claim this represents all stations.
- Present point-in-time status separately from longitudinal reliability.
- Keep full utilisation, queue and reliability analysis as optional only if operator logs are granted.

## 7. Title recommendation and implications

Recommended plain-language working title:

**Beyond Installation: Are EV Chargers Available on Karnataka's Highways?**

Possible subtitle for the academic document:

*A study of charging status and route coverage on selected highway corridors.*

This wording highlights the real problem without implying that a new mathematical optimisation algorithm is the main contribution. The analysis can combine actual reported status, a limited current-availability audit and spatial coverage. If no site-level current status can be collected, the paper must be described as an assessment of reported commissioning status and spatial coverage—not proof of operational availability or uptime.

## 8. Decision still to validate

Before fixing the final title:
1. Confirm whether EV Yatra can provide bulk status records or an accessible API.
2. Check whether selected CPO apps expose connector-level availability consistently.
3. Select a manageable number of corridors and a sample of sites for time-stamped validation.
4. Confirm whether the course scope permits a small field-verification component.

The core spatial coverage design remains feasible with public inventory and highway data. The claim about whether chargers are actually working requires this additional status-verification layer.
