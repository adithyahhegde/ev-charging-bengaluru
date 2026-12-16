# Research scope decision: Karnataka statewide

**Decision date:** 16 December 2026  
**Status:** Recommended primary scope; final research title and analytical design remain provisional pending Batch 4–6.

## 1. Recommendation

Expand the primary geography from Greater Bengaluru to Karnataka statewide. Retain Greater Bengaluru as one important urban sub-case, and analyse intercity highway corridors as a distinct network-planning layer.

The project should not become one undifferentiated map or one district-level regression. It should explicitly distinguish:
1. Statewide spatial distribution and district/RTO-level EV adoption.
2. Urban charging accessibility in selected major cities, with Greater Bengaluru as the most detailed city sub-case if its boundary data validate.
3. Intercity corridor connectivity and candidate fast-charging gaps along routes connecting major cities.

## 2. Why Karnataka is more defensible than Bengaluru alone

### Official registration evidence

The Ministry of Road Transport and Highways, in Lok Sabha Starred Question No. 68 answered on 4 December 2025, provided year-wise EV registrations for Karnataka and Bengaluru district:

| Year | Karnataka | Bengaluru district |
|---|---:|---:|
| 2023 | 152,313 | 91,128 |
| 2024 | 177,646 | 100,150 |
| 2025 to 27 November | 169,704 | 91,693 |

For 2025 to 27 November, the Bengaluru-district figure is approximately 54% of the statewide figure. The remaining registrations are outside Bengaluru district. Bengaluru district is not identical to Greater Bengaluru, and registration does not directly identify active vehicles, public-charging users or vehicle travel patterns.

Official source: https://sansad.in/getFile/loksabhaquestions/annex/186/AS68_pClC3j.pdf?source=pqals#page=2

### State policy creates a corridor-planning problem

The Karnataka Clean Mobility Policy 2025–30 (Government Order CI 117 SPI 2024(e), 11 February 2025; Karnataka Gazette 12 February 2025) names BESCOM as State Nodal Agency and states that fast charging/battery-swapping infrastructure is to be provided every 50 km on highways between prominent cities, explicitly mentioning Bengaluru–Pune and Bengaluru–Mysuru among examples.

Official policy: https://www.nitiforstates.gov.in/public-assets/Policy/policy_files/Karnataka%20Clean%20Mobility%20Policy%2C%202025-30.pdf

This is a policy intention and research benchmark, not evidence that the 50 km spacing has been achieved. It provides an observable planning question: where do existing public charging facilities lie relative to selected intercity corridors and the stated policy spacing?

### Official district-wise charger evidence exists

A Karnataka Legislative Council reply (LCQ-732, 21 February 2024) includes district-wise public EV charging station and connector counts.

Official reply: https://kla.kar.nic.in/council/Replies/unstarred/21022024/usq732%2821022024%29.pdf#page=7

This is a historical snapshot and stations must not be confused with connectors. The figures require reconciliation with newer BEE inventory records.

### Statewide EV registration dataset exists

Dataful's VAHAN-derived Karnataka dataset catalogue describes 84,829 monthly/year/RTO/manufacturer/fuel records covering 2014–2026, updated 2 December 2026.

Catalogue: https://dataful.in/datasets/21121/

It is an aggregated RTO-level data source and includes multiple hybrid/electric fuel labels. Actual file inspection and careful vehicle-technology classification are required.

## 3. Proposed analytical architecture

### Layer A — Statewide inventory and adoption
- Map charging sites and connectors from the national inventory across Karnataka.
- Aggregate or compare EV registrations at the actual available RTO/district level only after crosswalking administrative geographies.
- Compare station/connector supply, charger power mix and adoption by district/RTO, with clear caveats.
- Use district comparisons as descriptive or explanatory analysis, not as direct proof of unmet charging demand.

### Layer B — Urban accessibility
- Select major cities/urban clusters based on defensible data coverage and EV adoption.
- Examine road-network access to compatible public charging facilities.
- Compare accessibility across urban nodes.
- Retain Greater Bengaluru as a detailed sub-case because the GBA ward boundary and contextual spatial datasets have already been identified.
- Do not infer ward-level EV ownership from RTO-level registrations.

### Layer C — Intercity route and corridor connectivity
- Select major intercity corridors using official highway/network data and policy relevance.
- Map charger locations to road-network distances, not straight-line buffers alone.
- Calculate gaps between usable compatible fast-charging sites along corridors, subject to verifying public access, charger type, operational status and power.
- Test the 50 km Karnataka policy spacing as a benchmark, while identifying whether the policy wording refers to route distance, station spacing or an implementation plan in the original context.
- Separate corridor availability from real travel demand; without OD or traffic/charging-session data, label results as network coverage/accessibility rather than observed demand.

## 4. Why vehicle range is relevant, but must be handled correctly

An EV's usable trip range is model- and context-dependent. It can vary by vehicle category, battery capacity, load, speed, terrain, temperature, battery condition and charging access. Statewide research should therefore not assume one universal EV range.

For corridor analysis, use scenario bands and vehicle-category segmentation where reliable technical data exist. A sensitivity analysis can compare route coverage under different usable-range assumptions. Do not claim every EV can cover the same distance or that nominal range alone establishes charging sufficiency.

The study should also distinguish vehicle categories. Two-wheelers, three-wheelers, private cars, taxis, buses and goods vehicles have different range, charging-power, dwell-time and location requirements. Some use battery swapping rather than plug-in public charging.

## 5. Proposed research question directions

1. How is public EV charging infrastructure spatially distributed relative to EV adoption across Karnataka?
2. To what extent do urban charging networks provide road-network accessibility across major Karnataka cities?
3. How well does the existing public charging network support intercity corridor connectivity relative to Karnataka's stated 50 km fast-charging/battery-swapping policy intention?
4. Which districts, urban nodes and corridor segments should be prioritised for additional public charging infrastructure under transparent accessibility and capacity criteria?

The final question should be narrowed after literature review, actual file inspection and data-access feasibility.

## 6. Key risks and controls

| Risk | Required control |
|---|---|
| RTO boundaries do not align with revenue districts or municipal boundaries | Obtain official boundary crosswalk; aggregate only at a valid common geography |
| Bengaluru district differs from GBA/Greater Bengaluru | Treat as separate units and state exact definition |
| Station inventory includes outdated/inactive/private sites | Validate public-access flag, current status, operator directory and sample field audit |
| Connector count confused with station count | Preserve separate site, station/EVSE and connector identifiers |
| Statewide registration counts interpreted as actual charging demand | Treat as adoption context; seek OD/session/traffic data or transparent proxies |
| Corridor range assumptions too generic | Segment by vehicle class and conduct range sensitivity scenarios |
| Policy spacing presented as achieved | Use 50 km only as a policy benchmark and measure current gaps |
| Different spatial resolutions merged | Maintain separate analysis layers and document aggregation rules |
| Station utilisation claimed without sessions/meter data | Do not make this claim without CPO records |

## 7. Next steps

Batch 4 must test statewide availability and data access, including other ESCOMs in addition to BESCOM. Batch 5 must search statewide and corridor-based studies, not just Bengaluru. Batch 6 must decide whether the three-layer model can be supported with a common time period and consistent geography.

**Scope recommendation:** Karnataka statewide primary study; major-city accessibility comparisons; Greater Bengaluru detailed urban sub-case; intercity corridor analysis. The final title, research gap and objectives remain open until the evidence supports them.
