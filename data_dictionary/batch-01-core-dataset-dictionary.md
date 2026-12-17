# Batch 1 — Core dataset dictionary

This dictionary records observed catalogue schema and the variables required for later inspection. “Observed” means visible in source metadata/preview; it does not imply raw-file validation.

## Karnataka VAHAN-derived registrations (Dataful dataset 20379)

| Field | Type | Meaning | Use / caution |
|---|---|---|---|
| year | integer | Registration calendar year | Historical years reported as at 31 Dec; current year as-of-date |
| month | string | Registration month | Normalize to month number/date |
| state | string | State | Karnataka |
| rto | string | RTO name | Labels can vary |
| rto_code | string | RTO code | Best geography key, subject to historical changes |
| maker | string | Manufacturer | High cardinality; standardize carefully |
| fuel | string | Fuel/propulsion label | Explicitly select BEV category; inspect hybrids |
| value | integer | Registration count | Check TOTAL rows before aggregation |
| unit | string | Unit label | Absolute number in catalogue |
| note | string | Additional note | Catalogue metadata says zero non-null values in field |

Catalogue-reported shape: 1,094,886 rows × 10 columns; 2014–2026; 67 RTOs; 2,037 makers; 30 fuel labels. Raw CSV duplicate/null statistics not independently inspected.

## BEE charging inventory

Official BEE page currently exposes a PDF listing dated 26 October 2025 (7.4 MB). Exact column names must be extracted from the file before final dictionary is frozen. Potential fields in third-party structured catalogue descriptions include operator, ownership, state, district, city/village, location name, coordinates, charger type/rating and connector information. Treat these as candidate fields only.

## CEA monthly public charging consumption

Exact monthly report columns must be transcribed from downloaded report files. At minimum capture:
- report_month
- DISCOM/utility name
- reporting geography/state if shown
- electricity consumption value
- unit
- whether submission is missing, revised or provisional
- report publication/revision date

Do not assume the annual-report aggregate is a station-level observation.

## BESCOM historical EV consumption

Exact CSV headers remain unverified. Candidate concepts in catalogue description:
- financial_year
- number_of_chargers
- electricity_units/consumption
- unit definition
- geographic scope / BESCOM jurisdiction

Do not rename fields until raw CSV is inspected.


## BEE raw-file schema — inspected 17 December 2026

The supplied BEE PDF was actually parsed. Its source table has 12 columns; the research extract adds `pdf_page` as a provenance field.

| Field | Observed type / format | Meaning / handling |
|---|---|---|
| CPO Name | Text | Charge point operator label; normalize for matching but preserve source value. |
| Govt/Private | Text | Ownership category as published (e.g. Govt., Private). |
| State | Text | State label; Karnataka section extracted from pages 304–594. |
| District | Text | Published district label; retain raw spelling. |
| City/Village | Text | Published town/locality label. |
| Location | Text | Site/address description; useful for manual duplicate review. |
| Latitude | Decimal numeric | Source coordinate; no CRS formally stated. |
| Longitude | Decimal numeric | Source coordinate; coordinate anomalies remain flagged. |
| Types of Chargers Installed/Connector | Text | Connector / equipment label; standardize only in a derived field. |
| Charger Rating | Numeric | Published rating; unit not stated in the table header. |
| Connector Rating | Numeric | Published connector rating; unit not stated in the table header. |
| No. of Connector | Integer-like numeric | Published connector count; do not equate to site or EVSE count. |
| pdf_page | Integer (derived) | PDF page from which the row was extracted; provenance field, not a source column. |

**Observed extract:** 8,228 rows × 13 fields, no missing values in these fields. There are 1,825 exact duplicate copies across all extracted fields. A provisional CPO + normalized Location + coordinate key yields 6,132 distinct keys (437 repeated groups; 2,096 excess rows); do not treat this key count as verified physical sites. Ten rows fail a broad Karnataka coordinate plausibility rectangle and must remain flagged. The raw extract preserves those records and duplicates.

A preliminary connector-type screen for CCS-II, CCS, Combo (CCS-II+CHAdeMO) and CHAdeMO yields 737 raw rows and 506 provisional location-coordinate keys. This is not yet a validated fast-charging subset: ratings need unit confirmation, connector compatibility must match the chosen passenger-car standard, and locations must be routed/snapped.

## MHI / Lok Sabha annexure schema — inspected 17 December 2026

| Field | Description |
|---|---|
| serial_no | Annexure serial number (1–236). |
| omc | IOCL, BPCL or HPCL as printed. |
| corridor | Original corridor wording; retain without rewriting. |
| corridor_standardized | Derived grouping: Bengaluru-Pune NH-48; Bengaluru-Hyderabad NH-44; Bengaluru-Mysuru NH-275; Bengaluru-Chennai Expressway. |
| outlet_name | Retail-outlet name as printed. |
| latitude / longitude | Source coordinates; no formal CRS declared. |
| status_reported | Exactly Installed or Commissioned; preserve distinction. |
| pdf_page / table_row | Extraction provenance fields. |

Observed extract: 236 rows, no missing coordinates or status fields. Status totals: 149 Installed and 87 Commissioned. Six OMC/outlet/coordinate groups are potential duplicate records. This file is corridor-wide and OMC-specific; it is not a Karnataka-only inventory.
