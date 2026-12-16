# Batch 6 — Analytical design and feasibility for selected Karnataka highway segments

**Research cut-off:** 16 December 2026  
**Status:** Analytical design completed; implementation remains conditional on raw-file acquisition and GIS validation. No corridor-level spatial result, final route sample or candidate site is claimed in this batch.  
**ISA baseline:** Preserved. This batch does not change `viva/isa-baseline.md`.

## 1. Decision and analytical purpose

The core decision is to identify highway stretches where public passenger-car DC fast-charging access is weak, then screen candidate locations that could improve route coverage. The defensible core study is a **descriptive, empirical road-network accessibility and range-coverage assessment**.

It is not, on current evidence, an EV travel-demand forecast, an investment optimisation based on observed demand, a grid-capacity assessment or a charger-reliability study. Traffic-weighted siting is a separate conditional extension and must not be represented as the core model.

The analysis should answer, in sequence:

1. Which public passenger-car fast-charging sites are documented on each candidate Karnataka corridor section?
2. What does each source actually establish about listing, installation, commissioning and point-in-time status?
3. Can a driver access each eligible site from the relevant highway carriageway/interchange, and what is the along-route distance between successive compatible charging opportunities?
4. How do those gaps compare with transparent vehicle-specific usable-range scenarios and the separate Karnataka 50 km policy benchmark?
5. Which screened candidate zones would produce the largest measurable improvement in route coverage, subject to evidence about access?

## 2. Units of analysis and operational definitions

Keep the hierarchy explicit; do not count a connector as a site.

| Unit | Operational definition | Analysis use |
|---|---|---|
| Site / premises | Physical property or retail outlet | Geographic access and candidate-zone context |
| Charging station | Charging equipment system at a site | Inventory and operator/status linkage |
| EVSE | Independently managed charging equipment capable of charging one vehicle at a time | Operational status and power |
| Connector | Physical plug/socket endpoint, with standard and current rating | Passenger-car compatibility |
| Highway segment | Directed, routable part of a candidate corridor inside Karnataka | Route distance, chainage and coverage |
| Candidate zone | Existing, mapped, potentially accessible public roadside location screened for a future facility | Gap-improvement comparison |

**Public access** must be evidenced, not inferred from a coordinate. Record opening hours, access restrictions, toll-side/median constraints and whether a station is accessible from the relevant direction where known.

**Passenger-car fast charging** should be operationalised from connector standard, vehicle compatibility and published DC power. Do not impose an arbitrary kW threshold after looking at results. Before final inclusion, document the adopted definition from applicable Ministry of Power/BIS guidance and the passenger-car models in the scenario set. Keep AC-only points and incompatible connectors out of the primary fast-charging set, but retain them in a separate excluded-record log if they appear in the source.

**Status fields remain separate:** listed in inventory; installed; commissioned/operationalised as reported by source; app-reported available/unavailable at a timestamp; field-verified working/not working at a timestamp; unknown. Never collapse these into a single binary “operational” field.

## 3. Source-to-variable-to-method-to-output specification

| Variable / field | Primary source | Supplement / cross-check | Unit / grain | Method | Output and current feasibility |
|---|---|---|---|---|---|
| Site name, operator, coordinates | BEE public charging inventory, snapshot labelled 26 Oct 2025 | MHI/PIB 2 Dec 2025 annexure for OMC corridor records | Site / station record | Parse, standardise, retain source row and version; reconcile duplicates | Dated master inventory; **not yet feasible until raw BEE file is obtained and inspected** |
| Installed / commissioned | MHI/PIB corridor annexure, 2 Dec 2025 | Operator evidence where available | OMC station record | Preserve source status as categorical, not inferred | OMC-only status table; source-level counts are known, site-level data still need raw validation |
| Public access | BEE record / operator listing | Site/operator confirmation or field observation | Site | Evidence flag plus source and date | Eligible public-access subset; unknown stays unknown |
| EVSE / connector / DC power | BEE technical fields | CPO listing, OEM specifications and relevant BIS/Ministry guidance | EVSE / connector | Normalise standard, rated kW and equipment hierarchy | Passenger-car compatible fast-charger subset; raw completeness unverified |
| Highway alignment and geometry | OSM / Geofabrik routable road network | Validated official NH/expressway alignment or chainage, if available | Directed road edge / route segment | Filter road classes and route relation; validate connectivity and route continuity | Directed Karnataka corridor network; no raw route extraction yet |
| Station-to-highway access | Validated station coordinates + routable road graph | Site entrance / service-road / interchange evidence | Site-to-network path, km | Snap only within a documented tolerance; route over legal connected roads | Access detour and failed-snap register; not calculable until geometry and coordinates validated |
| Along-route station position | Directed route graph + validated station access path | Official chainage where reliable | Chainage, km | Map-match accessible station to route and compute cumulative network distance | Ordered station sequence and inter-station gaps |
| Passenger-car range | OEM model specifications | Independent road-test data only if methods and conditions are disclosed | Vehicle model, km | Build a small representative model set; preserve test cycle and source date | Vehicle-specific scenario inputs; not yet selected |
| Usable range / reserve | Derived from published range plus explicit analyst assumptions | Independent real-world tests where comparable | Vehicle-model scenario, km | Lower/base/higher usable-range cases; sensitivity to reserve and operating conditions | Scenario coverage, not a claim of guaranteed real-world range |
| Policy benchmark | Karnataka Clean Mobility Policy 2025–30, §4.3.1 | Later official implementation evidence, if located | 50 km policy spacing statement | Compare separately from vehicle-range feasibility | Policy benchmark comparison; intention, not implementation or universal engineering limit |
| Classified traffic volume (conditional) | IHMCL / NHAI survey records if accessible | Official toll-plaza counts with comparable classification and location | Vehicle class × direction × time interval × site | Validate location, time, class and method before matching to corridor | Optional exposure-weighted scenario only; downloadable compatible data not verified |
| EV share / EV OD trips (needed for EV charging demand) | Directly observed or official trip-level evidence, if available | None inferred from RTO totals | EV trips by corridor/time | Only use if direct, geographically and temporally aligned evidence exists | Currently unavailable; without it, traffic counts alone are not EV charging demand |
| Roadside amenities / settlement access | Add only if a candidate-site decision requires it | Official wayside amenity inventory / validated OSM POIs | Candidate site / amenity | Verify public entry, side of road, opening and spatial relevance | Optional candidate-screening attribute; do not bulk-collect |
| Grid capacity / land availability | Utility/site-owner engineering records | Formal site survey | Site / feeder / parcel | Separate due-diligence gate | Out of scope for ranking unless records are obtained; no grid or land-feasibility claim |

### Data integration and lineage

Create a canonical record with immutable `source_id`, `source_name`, `source_snapshot_date`, `source_row_id`, `retrieval_date`, `original_status`, `original_coordinates`, `normalised_coordinates`, `normalisation_rule`, `match_group_id` and `conflict_flag`.

Before merging BEE and MHI records, compare definition, reference date, geography, observation unit, coordinate precision, identifiers, operator/site names, charger class, connector/power fields and licence. Match in descending evidence order: exact stable identifier; operator + normalised site name + close coordinates; address + operator; then manual review. Coordinate proximity alone is not enough to merge two sites. Keep unresolved pairs as separate records with a conflict flag. Never overwrite source values; store harmonised values in separate columns.

BEE remains the primary public location inventory candidate. The parliamentary annexure remains an OMC-specific supplement/cross-check, not a second inventory to append wholesale.

## 4. Corridor screening and final sample selection

The four candidate corridors remain unchanged: Karnataka section of Bengaluru–Pune (NH-48); Karnataka section of Bengaluru–Hyderabad (NH-44); Bengaluru–Mysuru (NH-275); Karnataka section of Bengaluru–Chennai Expressway.

Do not select a final subset based on the currently known OMC counts alone. Screen each corridor only after the raw location file and road geometry are available.

| Screening gate | Evidence required | Pass condition |
|---|---|---|
| Route identity | Official NH/expressway designation, OSM route relation/road class and state boundary | A reproducible Karnataka-only directed route can be traced; unresolved alignment sections are documented |
| Network quality | Connected routable road graph, bridges/ramps/service roads and directionality | No unexplained breaks; access from each carriageway/interchange can be represented |
| Station coverage | BEE records plus OMC cross-check, coordinates and operator/site identity | Enough geocoded, potentially eligible records to conduct a meaningful route audit; missing coverage is quantified |
| Comparability | Consistent definitions, dates, geography and observation unit | A common analytical subset can be formed without silently mixing incompatible records |
| Technical eligibility | Public access, passenger-car connector compatibility and DC power fields | Inclusion/exclusion can be justified from evidence; unknown fields remain unknown |
| Reproducibility | Raw-file version, route snapshot, licence and processing log | Another analyst can reproduce the route and inventory subset |

**Corridor inclusion must be evidence-led.** If a corridor has only a handful of OMC records but BEE has wider coverage, do not conclude that it is under-served from OMC data. If BEE raw fields cannot be validated, either defer that corridor or explicitly narrow the claim to the OMC-reported subset. Report the reason for excluding any candidate corridor.

## 5. GIS and road-network workflow

1. **Acquire and freeze inputs.** Save source file name, publisher, snapshot/extract date, retrieval timestamp, licence, checksum, coordinate reference system and data dictionary. Do not commit large raw files; store checksums and acquisition instructions.
2. **Validate coordinates.** Check latitude/longitude ranges, missing coordinates, duplicate coordinate clusters, swapped axes, outliers and whether points fall inside Karnataka / plausible corridor buffers. Do not silently repair a coordinate; retain raw and corrected fields plus rule.
3. **Build the directed route graph.** Use OSM/Geofabrik roads filtered to the relevant NH/expressway alignment. Preserve direction, one-way restrictions, access restrictions, ramps, service roads and turn connectivity. A route relation or name match alone is not enough; manually inspect ambiguous sections against official alignment evidence.
4. **Check topology.** Test disconnected components, dangling ends, missing bridges/ramps, motorway access, route discontinuities and implausible detours. Separate main carriageway from service road and opposite carriageway.
5. **Snap stations carefully.** Do not use nearest Euclidean point as proof of access. Compute a legal road-network path from the site entrance (if known) to the route. Define and report a snapping tolerance after inspecting coordinate accuracy; classify failed/ambiguous snaps instead of forcing them.
6. **Map-match and chainage.** For each accessible station, record direction/side, route chainage and the access path. A station on the opposite carriageway is not automatically accessible without a legal interchange or crossing.
7. **Compute route gaps.** Sort eligible charging opportunities by route chainage and direction. For consecutive stations, calculate along-network gap (g_i=s_{i+1}-s_i). Also retain site-access detour (a_i). Report maximum, median and distribution of gaps, but do not hide large gaps behind a corridor average.
8. **Validate manually.** Inspect a sample of route segments, station snaps and access paths on maps/satellite imagery or official maps. Record date and validation outcome. OSM completeness is not assumed.

Use a suitable projected CRS for Karnataka distance calculations (choose the local UTM zone(s) after checking corridor extent, or use geodesic/network distances with a documented method). Do not calculate planar kilometre distances directly in EPSG:4326 degrees.

### Core spatial measures

- Route length (L): directed, routable Karnataka corridor length in km.
- Eligible station count (N): unique public passenger-car-compatible DC fast-charging sites with sufficient evidence for inclusion; report unknown eligibility separately.
- Site access detour (a_i): shortest legal road-network distance from site entrance/access point to the corridor, km.
- Along-route gap (g_i): directed route distance between consecutive eligible charging opportunities, km.
- Maximum gap (G_{max}=max(g_i)), plus median and upper quantiles.
- Policy-gap flag: (g_i>50) km, shown only as a comparison with the Karnataka policy statement, not as an automatic engineering failure.
- Scenario gap flag: (g_i>R_{usable,m,s}) for vehicle model (m) and usable-range scenario (s), with access detours/reserve assumptions treated consistently.

If route access is not directionally resolved, report a corridor-level proximity measure only and do not claim that the site is reachable from both directions.

## 6. Vehicle-range and compatibility scenarios

The scenario set should use a small, transparent group of passenger-car models with official OEM specifications and a compatible DC connector (for example, CCS2 where supported by the inventory). Do not mix two-wheelers, buses or trucks into the core passenger-car range analysis.

For each model record: model/variant, model year, battery capacity, OEM claimed range, test cycle, DC connector, maximum DC input power and source URL/access date. A Government of India parliamentary annexure dated 20 March 2025 lists examples of passenger EV models, CCS-II compatibility and published ranges, but it is a secondary compilation and should be cross-checked against current OEM specifications before use. Hyundai's official CRETA Electric page, for example, specifies CCS2 and MIDC range by battery variant; use manufacturer data for model identity and connector, not as a guarantee of highway range.

Do not label the OEM test-cycle range “usable highway range”. Define:
- **Lower usable-range scenario:** conservative range after a clearly stated reserve/operating-condition assumption.
- **Base scenario:** central usable range assumption with the basis stated.
- **Higher scenario:** less conservative assumption, still below or equal to the published certified range.

The numerical reserve factors must be fixed before interpreting results, justified with credible evidence or explicitly labelled analyst sensitivity assumptions. Show results across scenarios; do not select the one that makes the network look best. If robust independent real-world highway range data cannot be obtained, present scenario values as sensitivity assumptions rather than measured performance.

Compatibility is evaluated at connector/EVSE level, not merely station name. A site with an incompatible connector or unknown connector must not count as an eligible charging opportunity in the primary scenario. Power matters for fast-charging eligibility, but actual charging time also depends on vehicle acceptance curve, battery state/temperature and station sharing; do not infer charge duration from rated kW alone.

## 7. Coverage analysis and candidate-location screening

### 7.1 Existing network coverage

For each route and vehicle scenario:
- identify consecutive eligible charging opportunities;
- compare each gap with the usable-range scenario;
- identify route stretches that exceed the scenario range;
- include access detours and directional restrictions where known;
- report both the 50 km policy comparison and vehicle-range scenario results separately.

A simple gap-based screen is appropriate for the initial empirical audit. It is transparent and auditable, unlike a complex optimisation model unsupported by local demand data.

### 7.2 Candidate zones

Generate candidate zones only from documented, potentially accessible public roadside locations such as existing wayside amenities, fuel/retail sites or highway service areas. Do not invent coordinates or assume land availability. A candidate zone is a screening location, not an approved site.

For each candidate (c), calculate the marginal coverage improvement under each vehicle scenario, for example:
- reduction in the maximum uncovered route gap;
- reduction in the number/length of route intervals exceeding usable range;
- additional route length made reachable within the chosen range assumption;
- access detour and directionality.

Use a transparent lexicographic ranking: (1) closes a currently range-infeasible gap; (2) greatest reduction in uncovered interval / maximum gap; (3) lowest evidenced access detour; (4) documented public amenity/access evidence. Avoid arbitrary weighted sums or AHP weights unless the criteria and weights are independently justified and sensitivity-tested.

If candidate coordinates, legal access, land ownership or power capacity are unknown, label the result **candidate zone for further feasibility study**, not a recommended build site.

## 8. Core model versus conditional traffic-weighted extension

| Dimension | Core spatial coverage/accessibility model | Conditional traffic-weighted model |
|---|---|---|
| Minimum data | Validated station inventory, route geometry, connector/power compatibility, model-specific range assumptions | All core data plus classified traffic counts matched by location, direction, time period and vehicle class; preferably EV share or EV OD evidence |
| Unit | Directed route segment / station gap | Directed route segment × time period × vehicle class |
| Main question | Where does the existing network fail the stated access/range scenarios? | Which gaps coincide with higher observed traffic exposure, and how does that alter candidate priorities? |
| Method | Road-network accessibility, chainage gaps, range-scenario coverage and marginal coverage gain | Traffic exposure-weighted gap ranking or flow allocation, only if count locations/time periods/classes align; EV-demand model only with defensible EV share/OD data |
| Output | Coverage maps, gap table, scenario sensitivity, candidate-zone shortlist | Exposure-weighted priority comparison, with assumptions and traffic data limitations |
| Current feasibility | Feasible in design; raw BEE and OSM validation still outstanding | Conditional; no compatible downloadable selected-corridor count file verified |
| Permitted claim | Spatial accessibility / range coverage assessment | Traffic-exposure-weighted spatial priority, if counts are validated; not EV charging demand forecast without EV trip/share evidence |

**Critical distinction:** classified total traffic is not EV charging demand. Even a valid passenger-car count measures exposure, not the number of EVs needing a charge. A demand-weighted model would require compatible EV share and preferably origin-destination/trip-length or observed EV corridor-flow data. VAHAN/RTO registrations are not a substitute.

IHMCL's ATCC programme establishes a route by which classified counts may exist, but the existence of a survey programme does not prove that a public, downloadable and corridor-matched dataset is available. Until the actual file is obtained, keep this extension out of the core results.

## 9. Benchmark and policy interpretation

Karnataka Clean Mobility Policy 2025–30, section 4.3.1, states an intention to provide fast-charging/battery-swapping facilities every 50 km on highways between prominent cities, naming Bengaluru–Pune and Bengaluru–Mysuru as examples. Use 50 km as a **policy benchmark** only.

The Ministry of Power's 17 September 2024 national guidelines also contain separate deployment-density recommendations, including charging stations every 20 km on both sides of highways/expressways/major roads and a separate 100 km provision for long-range/heavy-duty EVs with minimum charger capacity conditions. These are different policy provisions with different scopes; do not blend them into one universal spacing rule. The ISA comparison remains the Karnataka 50 km policy statement.

## 10. Feasibility gates, risks and fallbacks

| Risk / blocker | Test | Fallback and interpretation |
|---|---|---|
| BEE PDF not downloadable/parseable | Obtain official PDF, record checksum, extract rows and inspect schema | Use OMC annexure only for an explicitly OMC-bounded analysis; do not call it complete public inventory |
| Duplicate or overlapping BEE/MHI sites | Stable ID/operator/name/address/coordinate matching and manual review | Keep uncertain matches separate and report duplicate/conflict range |
| Missing / poor coordinates | Coordinate validation and map inspection | Exclude from network calculations but retain in inventory with reason |
| Incomplete OSM route relation or geometry | Compare road class, route alignment, connectivity and official NH maps | Narrow to validated route subsections; do not force a route through gaps |
| Wrong carriageway / inaccessible site | Directional graph, service-road and interchange inspection | Report proximity only or exclude from directional access claim |
| Missing connector / power details | CPO/OEM verification | Unknown eligibility; exclude from primary compatible count, include in sensitivity table |
| OEM range not comparable to real highway use | Preserve test cycle and build explicit reserve scenarios | Sensitivity analysis only; no guaranteed range claim |
| No live status API / CPO data | Test documented endpoint and app status; request access only if necessary | Timestamped spot-check sample; no uptime claim |
| No classified traffic file | Verify IHMCL/NHAI release and exact data fields | Core spatial model only |
| No EV OD / EV share | Search official route-level evidence | Do not call total-traffic weighting EV charging demand |
| No land/grid/site engineering data | Check only for shortlisted candidate zones | Candidate zones for further investigation, not build recommendations |
| ODbL obligations | Record extract, date, attribution and intended redistribution | Attribute OpenStreetMap and comply with ODbL; review obligations before publishing derived database |

### Raw-data validation status at the end of this batch

No raw BEE inventory or Karnataka road-network extract was downloaded and inspected in this batch. The existing source register explicitly records the earlier direct-download/DNS blocker. Therefore, no row count, field completeness, duplicate rate, coordinate quality, route connectivity, station snap rate, corridor coverage statistic or final corridor subset is reported here. The analytical workflow is specified, but execution of GIS measures remains a later validation task once raw inputs are available.

## 11. Required implementation sequence after raw files become accessible

1. Acquire BEE raw PDF and parse it; capture exact file version, checksum, page/table extraction method, row count and schema.
2. Extract MHI annexure records to a separate OMC table; compare with BEE, preserve conflicts and document matching rules.
3. Select corridor alignments and Karnataka boundaries; freeze the route geometry version and CRS.
4. Obtain a routable Karnataka OSM extract (or clip a documented Geofabrik India extract); retain ODbL attribution and extract date.
5. Validate route graph, access roads, station coordinates and directional station-to-route paths.
6. Apply the pre-registered charger and vehicle compatibility rules.
7. Select representative passenger-car models and set lower/base/higher usable-range assumptions before computing gaps.
8. Produce route-level gap and scenario coverage tables/maps; perform manual QA.
9. Screen candidate zones by marginal coverage gain and evidenced access.
10. Add traffic weighting only after actual compatible traffic records and, for an EV-demand claim, EV-specific share/OD evidence are secured.

## 12. Sources checked for this batch

1. Ministry of Heavy Industries / Press Information Bureau. (2 December 2025). *Readiness of Highways and Expressways to Support Electric Vehicles*, PRID 2197548. https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548 — OMC corridor counts and annexure; source scope is OMC-specific.
2. Ministry of Power, Government of India. (17 September 2024). *Guidelines for Installation and Operation of Electric Vehicle Charging Infrastructure–2024*. https://www.powermin.gov.in/static/uploads/2025/07/0778e46ab2a12de26bf3d9f2239db9c1.pdf — applies to public/semi-public/private and highway/expressway charging infrastructure; includes national deployment guidance.
3. Government of Karnataka. (2025). *Karnataka Clean Mobility Policy 2025–30*, §4.3.1. https://peak-files.estonetech.in/peak-data-files/Karnataka%20Clean%20Mobility%20Policy%202025.pdf — 50 km policy intention for highways between prominent cities.
4. Geofabrik. (accessed 16 December 2026). *OpenStreetMap data for India*. https://download.geofabrik.de/asia/india/index.html — India PBF extract listed at approximately 1.6 GB; catalogue page, not a downloaded/inspected raw file.
5. OpenStreetMap Foundation. *Copyright and License*. https://www.openstreetmap.org/copyright — ODbL attribution and share-alike requirements.
6. Ministry of Heavy Industries / Lok Sabha. (20 March 2025). *Unstarred Question No. 3336 annexure: charging durations of different electric vehicles*. https://sansad.in/getFile/loksabhaquestions/annex/184/AU3336_w2BCT4.pdf?source=pqals — secondary government compilation of selected passenger-car range and connector examples; verify against OEM sources.
7. Hyundai Motor India. *CRETA Electric specifications*. https://www.hyundai.com/in/en/find-a-car/creta-electric/specification — official example of model/variant battery, MIDC range and CCS2 specification; not a real-world highway range guarantee.
8. IHMCL. *Traffic Survey / ATCC programme*. https://ihmcl.co.in/traffic-survey-page/ — survey programme lead; does not establish public availability of a corridor-matched raw traffic file.
9. Ministry of Heavy Industries / PIB. (27 March 2026). *Operationalisation of EV charging stations by OMCs* (PRID 2246042). https://www.pib.gov.in/PressReleasePage.aspx?PRID=2246042 — statewide OMC aggregate, not corridor-level current status.

**Access date:** 16 December 2026.

## 13. Batch 6 conclusion

The core spatial coverage/accessibility model is analytically defensible and does not require traffic data. It requires successful validation of the BEE location inventory, OMC corridor records, Karnataka highway geometry, station access paths and passenger-car connector/range inputs. None of those raw spatial joins is claimed complete in this batch.

The traffic-weighted extension is conditional and should be omitted if comparable classified counts cannot be obtained. Even with total passenger-car traffic, an EV charging-demand claim additionally requires defensible EV share and route/OD evidence.

The ISA title, central question, four objectives, candidate corridors and baseline methodology remain frozen. Batch 7 can now translate this analytical design into measurable hypotheses and align every objective with a feasible variable, method and output, without editing the locked baseline.
