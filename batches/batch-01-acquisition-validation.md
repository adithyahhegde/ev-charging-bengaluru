# Batch 1 — Reproducible acquisition and validation checklist

This is a local execution recipe. It does not claim the source files were downloaded during this research run.

## Suggested local environment

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install pandas pyarrow openpyxl requests beautifulsoup4 pdfplumber tabula-py geopandas shapely pyproj
```

Java may be required for tabula-py. If PDF tables are poorly structured, test Camelot or use pdfplumber plus manual verification.

## Download/record

For each source, create a manifest with:
- source_url
- retrieval_timestamp_utc
- publisher
- title
- publication_or_reference_date
- local_filename
- file_size_bytes
- sha256
- licence/terms
- format
- notes

Do not commit source files until licence/redistribution permission is clear.

## VAHAN-derived Karnataka CSV checks

1. Download the CSV from https://dataful.in/datasets/20379/ or reproduce a VAHAN public dashboard extract.
2. Confirm the file has the ten catalogue fields: year, month, state, rto, rto_code, maker, fuel, value, unit, note.
3. Confirm observed row count against catalogue's 1,094,886, allowing for refresh/version differences.
4. Check nulls, negative values, duplicate rows and duplicate keys.
5. Inspect fuel labels; separately report BEV and strong hybrid EV. Do not combine without justification.
6. Identify TOTAL rows and ensure aggregation does not double count maker-level records.
7. Validate annual totals against VAHAN dashboard for selected years and RTOs.
8. Keep current-year partial period separate from complete historical years.

## BEE inventory checks

1. Download official PDF from BEE E-Mobility page: https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345
2. Save original PDF and SHA-256.
3. Extract all tables; manually reconcile page breaks and repeated headers.
4. Confirm what one row represents (site, EVSE or connector).
5. Normalize state/district/operator names.
6. Check coordinate presence, numeric ranges, swapped latitude/longitude, duplicates and points outside India.
7. Geocode only as a separate derived field; never overwrite published coordinates.
8. Filter Greater Bengaluru only after study boundary is fixed.

## CEA monthly reports

1. Use official archive: https://www.cea.nic.in/reports/dashboardView?headingId=107&lang=en&source=archive&subHeadingId=1003&subSubHeadingId=10015&title=Electric+Vehicle+Charging+Station+%2F+Power+Consumption
2. Download available PDF/Excel files for the intended period.
3. Make a month-coverage table and flag missing months.
4. Preserve DISCOM names and original units; create a normalized copy separately.
5. Record whether data are actual, provisional, revised or incomplete.
6. Cross-check annual aggregates against CEA Annual Report 2025–26.

## BESCOM CSV

1. Open https://www.data.opencity.in/dataset/bescom-ev-consumption-data
2. Retrieve the CSV resource URL through the CKAN resource listing/API.
3. Confirm upstream attribution and licence.
4. Inspect whether observations are annual, financial-year, station-level or aggregate.
5. Document that BESCOM territory includes areas outside Greater Bengaluru.

## Common validation code (after files are acquired)

```python
import hashlib
from pathlib import Path
import pandas as pd

def sha256(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(1024 * 1024), b""):
            h.update(chunk)
    return h.hexdigest()

def inspect_csv(path, key_columns=None):
    df = pd.read_csv(path)
    print("file:", path)
    print("sha256:", sha256(path))
    print("shape:", df.shape)
    print("columns:", list(df.columns))
    print("null_pct:")
    print((df.isna().mean() * 100).round(2).to_string())
    if key_columns:
        print("duplicate_key_rows:", int(df.duplicated(key_columns).sum()))
    print("exact_duplicate_rows:", int(df.duplicated().sum()))
    return df

# Example:
# registrations = inspect_csv("karnataka_vahan.csv",
#     ["year", "month", "rto_code", "maker", "fuel"])
```

This code is a starting validation utility, not a substitute for checking TOTAL rows, source-specific definitions or temporal revisions.


## Re-attempted raw-file validation — 16 December 2026

This run repeated acquisition attempts for the earliest open Batch 1 gate. It did **not** complete raw-file inspection.

### BEE public charging inventory
- Re-opened the official BEE E-Mobility page. It was reachable and its footer showed “Last Updated On December 04, 2026”.
- The page still identifies the available public charging-station file as “EV Public Charging Stations Data till 26th October 2025”, PDF, 7.4 MB. The page does not expose a stable direct PDF URL in the rendered research interface.
- A direct runtime HTTP request to the BEE host failed before HTTP response with DNS resolution error: Temporary failure in name resolution. No PDF bytes were obtained; no checksum, page count, table extraction, row count, field list, coordinates, missingness or duplicate statistics can be reported.
- The newer page-modification date is not a newer inventory snapshot. Keep the inventory reference date as 26 October 2025.

### Other Batch 1 source checks
- Dataful's Karnataka VAHAN dataset page is currently discoverable and still exposes catalogue metadata (1,094,886 rows, 10 columns, 2014–2026, last updated 2 December 2026) and a ten-field preview. The actual CSV/Parquet/XLSX payload was not obtained; all raw-row checks remain outstanding.
- CEA's official EVCS/PCI archive currently exposes monthly report entries through June 2026 on the separate EV Power Consumption Report page. This is archive-level evidence only. No report file was downloaded or parsed, so month completeness, table schema, Karnataka/BESCOM row presence and revisions remain unverified.
- OpenCity's BESCOM resource metadata exposes a CSV resource (356 bytes; resource updated 25 November 2025) with headers/columns shown as 2022-23, 2021-22 and 2020-21. The direct resource URL could not be opened by the browser; the runtime has no DNS access. The 356-byte catalogue size is metadata, not proof of inspected CSV contents.

### Reproducible blocker and decision
The public web research interface can render catalogue pages and their metadata, but the execution container cannot resolve external hosts and the BEE/CEA/Dataful resource controls do not yield a stable downloadable payload through the available interface. This is an access-layer blocker, not evidence that the files do not exist.

**No raw dataset is marked inspected.** Batch 1's raw-file acceptance criterion remains unchecked. The defensible fallback is to retain the existing source-specific acquisition recipes and obtain the actual files through a browser-enabled local environment or user-provided uploads, then calculate SHA-256 and run the checks above. Do not substitute third-party parsed station counts for BEE raw validation.


## Successful user-uploaded PDF inspection — 17 December 2026

The user supplied the official BEE public charging inventory PDF and the MHI/Lok Sabha corridor annexure. Both PDFs were downloaded to the execution workspace from the conversation attachments, inspected as actual files, and parsed. This supersedes the 16 December acquisition blocker for these two sources only.

### BEE public charging inventory
- Official listing: https://www.beeindia.gov.in/show_content.php?lang=1&level=2&lid=67&ls_id=345
- Official listing title: “EV Public Charging Stations Data till 26th October 2025”. Treat 26 October 2025 as the inventory snapshot date. The PDF's embedded metadata gives a creation date of 17 February 2026; this does not change the inventory reference date.
- Uploaded PDF: `EV_PCS_Data_29277.pdf`; 1,159 pages; 7,942,286 bytes; SHA-256: `f519218fa96a04f57b3c56e919a8045133e7df1307a77710cca0076ab25b6882`.
- The Karnataka state section was extracted from PDF pages 304–594 inclusive (291 pages).
- Extracted result: 8,228 table records and 13 columns (12 source columns plus extraction provenance `pdf_page`). Source columns: CPO Name, Govt/Private, State, District, City/Village, Location, Latitude, Longitude, Types of Chargers Installed/Connector, Charger Rating, Connector Rating, No. of Connector.
- No missing values were detected in these 13 extracted columns.
- 1,825 rows are exact duplicate copies when comparing all 13 extracted columns, including page provenance. A separate provisional key (normalized CPO name + normalized location text + reported latitude + longitude) gives 6,132 distinct keys, 437 repeated groups and 2,096 excess records. This is a duplicate-review diagnostic, **not** a verified count of unique physical stations. Keep raw rows and page provenance; do not silently deduplicate.
- 10 records fail a broad Karnataka coordinate plausibility rectangle (latitude 11–19, longitude 73–79.5). These include six records where latitude equals longitude, two OLA records with longitude values 7.543348 / 7.488000 (one of them appears twice), and one BPCL CHELUR record at 30.12, 96.12. Flag these records; do not auto-correct them.
- Charger/connector labels are mixed: LEV AC, Bharat AC, CCS-II, CCS, Type-II AC, LEV DC, Bharat DC and CHAdeMO variants. A preliminary CCS-II/CCS/Combo/CHAdeMO screen yields 737 rows and 506 provisional CPO-location-coordinate keys. This is only a connector-based candidate subset, not yet a confirmed passenger-car fast-charger/site count.
- `Charger Rating` and `Connector Rating` appear as numeric fields, but the table header does not state units. Do not assume or label these values as kW without additional source confirmation.
- No CRS is explicitly declared in the PDF. The decimal-degree appearance and broad-range checks do not establish a formal CRS.

### MHI / Lok Sabha corridor annexure
- Source: Ministry of Heavy Industries, Lok Sabha Unstarred Question No. 396, answered 2 December 2025.
- Official PDF: https://sansad.in/getFile/lsapps/loksabhaquestions/annex/186/AU396_LRFGM0.pdf?source=lsapps
- Uploaded PDF: `_lsapps_loksabhaquestions_annex_186_AU396_LRFGM0.pdf`; 20 pages; 565,673 bytes; SHA-256: `ecc81787807b8aec22272509e74833dc9790e15b34d544b708657facd7accab7`.
- Location-wise annexure pages 3–20 contain 236 records. The extracted schema retains serial number, OMC, raw corridor label, outlet name, latitude, longitude, reported status, PDF page and source table row. A separate `corridor_standardized` field groups spelling variants without overwriting the raw source label.
- No missing coordinates or status values were detected in the 236 records. Reported statuses reconcile to 149 `Installed` and 87 `Commissioned`.
- Standardized corridor totals and reported status: NH-48 109 (60 Installed, 49 Commissioned); NH-44 64 (41, 23); NH-275 33 (22, 11); Bengaluru–Chennai Expressway 30 (26, 4). These reconcile to the answer's summary table.
- Six repeated OMC/outlet/coordinate groups were flagged for review: four IOCL groups on NH-48 (Gouda Petroleums, Star Fuel Junction, Bhagawan Sri Balaji Fuels, Naga Shree Service Station), one IOCL group on NH-275 (K Kempegowda Service Station), and one HPCL group on NH-44 (Balaji Service Station). Retain all source rows pending reconciliation.
- The annexure is OMC-specific and its corridor records include locations outside Karnataka. Do not treat all 236 as Karnataka sites or as a complete public/private charging inventory. Final state/corridor inclusion requires a route alignment and Karnataka boundary overlay.
- The answer states that no comprehensive highway-readiness assessment had been carried out and that no specific study to determine adequacy on these routes had been conducted. This is the Ministry's reported position as of 2 December 2025, not a present-day assessment.

### File access, licensing and repository decision
- The raw source PDFs were inspected locally. Their SHA-256 values are recorded above.
- The BEE listing and the parliamentary PDF did not display a source-specific reuse licence for these exact files during this review. The Government Open Data Licence–India allows reuse of datasets offered under that licence, but the availability of a government PDF alone does not prove that this particular file has been offered under GODL: https://data.gov.in/Godl .
- The repository is public. Therefore, the original PDFs and row-level extracts are **not mirrored in GitHub** in this run. This is a source-licensing precaution, not a claim that the files are restricted. The repository records source links, file checksums and non-row-level QA findings. User-local CSV extracts are supplied separately in the conversation.
- Other Batch 1 contextual sources (VAHAN-derived registrations, CEA monthly reports and BESCOM aggregate data) remain at catalogue/metadata level; they were not supplied as raw files in this run.

### Remaining validation
- No final Karnataka boundary clip, road-network snapping, charger-to-route linkage or final corridor selection has been performed.
- Connector eligibility and fast-charger power eligibility remain separate checks.
- No live status, availability history, sessions, uptime, utilisation, queues or charging energy are inferred from these inventory PDFs.
