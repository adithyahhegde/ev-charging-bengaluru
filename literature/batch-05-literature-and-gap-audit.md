# Batch 5 — Academic literature and research-gap audit

**Search cut-off:** 16 December 2026  
**Status:** Targeted, evidence-led literature audit completed for the current batch. This is not a PRISMA-compliant systematic review: subscription database searches, citation chaining and full-text appraisal of every candidate have not been completed. The gap below is therefore defensible as a *provisional empirical gap*, not a claim of global novelty.

## 1. Executive finding

Highway EV charging location and range-coverage modelling are mature international research areas. Established work already covers continuous corridor facility location, flow-refuelling, range-constrained network coverage, driver charging choice/range anxiety, traffic-aware multi-criteria siting, and OD-based allocation/capacity optimisation. Indian research already includes GIS-MCDM charging-site selection, urban planning, spatial deployment frameworks and recent energy-justice approaches. Indian public agencies have also published corridor-specific work for zero-emission trucks, including the Chennai–Bengaluru corridor.

Consequently, this project must **not** claim novelty in EV charger placement, GIS suitability mapping, range coverage, MCDM, MILP, PSO, traffic-weighted siting or the first study of Karnataka/Indian highway charging.

The most defensible potential contribution remains a bounded, empirical **passenger-car public fast-charging corridor audit**: reconcile dated national inventory records with corridor-specific official records; retain distinctions between listed/installed/commissioned and point-in-time checked status; test actual routable road-network access and vehicle-compatible usable-range scenarios on selected Karnataka route segments; then identify residual coverage gaps. The specific contribution depends on successful raw-data validation and may need to narrow to corridors with comparable records.

## 2. Search method and limits

### Search concepts used

Searches covered combinations of:
- “electric vehicle” / EV / fast charging;
- highway, intercity, en-route, corridor, expressway;
- charging station location, facility location, range coverage, flow-refuelling;
- accessibility, route coverage, range anxiety, charging choice;
- GIS, MCDM, suitability, weighted sum, AHP, entropy, CRITIC, TOPSIS, WASPAS;
- traffic-weighted, OD flow, demand allocation, capacity sizing;
- India, Karnataka, Bengaluru, Kerala, Telangana, Chennai–Bengaluru.

### Source hierarchy

1. Peer-reviewed journal articles and publisher records for methods and publication details.
2. Government/technical reports for Indian implementation context and corridor precedents.
3. Bibliographic aggregators only as discovery/cross-check tools, not as the sole basis for substantive claims.

### Inclusion logic

Included studies that directly address at least one of: highway/intercity location, route/range coverage, en-route charging choice, highway site suitability, Indian spatial deployment, or relevant Indian corridor policy/planning. Excluded general EV adoption, battery chemistry, charging control and urban-only work unless it helps delimit the Indian literature.

### Limits

- This is a targeted search, not an exhaustive database search across Scopus, Web of Science, IEEE Xplore, TRID and Google Scholar with reproducible exports.
- Some publisher full texts are subscription-gated. For those, claims are restricted to publisher abstracts/metadata or bibliographic records.
- Search results and publisher pages were checked on 16 December 2026. Recent 2026 publications may not yet have accumulated citations or independent replication.
- A full review should still add forward/backward citation chaining and screen duplicates, conference versions and journal extensions.

## 3. International highway and intercity literature

| Study | Verified method / setting | What it establishes | Implication for this project |
|---|---|---|---|
| Sathaye & Kelley (2013), “An approach for the optimal planning of electric vehicle infrastructure for highway corridors,” *Transportation Research Part E*, DOI: https://doi.org/10.1016/j.tre.2013.08.003 | Continuous facility-location planning for highway corridors; Texas Triangle application; addresses demand uncertainty. | Corridor facility location is an established problem, not a novel contribution by itself. | Cite as foundational framing; do not present corridor charger placement as new. |
| Yılmaz & Yagmahan (first published 14 Sep 2021; journal issue 2022), “Range coverage location model…to cover intercity travels,” *International Journal of Energy Research*, 46(2), 1538–1552, DOI: https://doi.org/10.1002/er.7268 | Binary integer Range Coverage Location Model (RCLM) and RCLM-Max; link- and network-based variants; Turkish highway network. | Intercity network continuity under minimum vehicle range has already been formally modelled. | Direct methodological precedent for range-scenario corridor continuity. Our contribution cannot be “introducing range coverage.” |
| Skaloumpakas, Spiliotis & Sarmas (2022), “A Multi-Criteria Approach for Optimizing the Placement of Electric Vehicle Charging Stations in Highways,” *Energies*, 15(24), 9445, DOI: https://doi.org/10.3390/en15249445 | Iterative multi-criteria highway placement; criteria include traffic intensity, interchange/city proximity and existing chargers; Egnatia Motorway case. | Practical highway placement can combine range constraints and multiple siting criteria without relying only on complex optimisation. | Candidate-location ranking is not new. Use only criteria supported by our own data. |
| Liu et al. (2022), “Electric Vehicle Charging Station Location Model considering Charging Choice Behavior and Range Anxiety,” *Sustainability*, 14(7), 4213, DOI: https://doi.org/10.3390/su14074213 | Flow-capturing model for expressway/national-highway intercity trips; charging choice and range anxiety; heuristic solution and Jilin application. | Driver behaviour and range anxiety have been integrated into intercity station location models. | Do not claim behavioural range anxiety modelling unless primary behavioural/OD evidence is available. |
| Gulbahar et al. (2023), “Optimizing Electric Vehicle Charging Station Location on Highways: A Decision Model for Meeting Intercity Travel Demand,” *Sustainability*, 15(24), 16716, DOI: https://doi.org/10.3390/su152416716 | Forecasts EV numbers in Türkiye and uses projections as inputs to a highway facility-location model to choose station locations and charger numbers. | Highway siting can couple demand projection with location and charger-count decisions. | Our study is not demand forecasting; without defensible OD/travel data, retain a coverage audit. |
| Zeng, Xie, Xu & Chen (2024), “Optimal en-route charging station locations for electric vehicles with heterogeneous range anxiety,” *Transportation Research Part C*, 158, 104459, DOI: https://doi.org/10.1016/j.trc.2023.104459 | En-route location model with heterogeneous range anxiety/range and route or trip-choice considerations. | Heterogeneous range and route choice are established modelling dimensions. | Use transparent vehicle-specific scenarios; do not overstate novelty from multiple range cases. |
| Zeng & Xie (2024), “A comparative analysis of modeling and solution methods for the en-route charging station location problems within uncongested and congested highway networks,” *Multimodal Transportation*, 3(3), 100150. Bibliographic record: https://trid.trb.org/View/2424325 | Compares modelling/solution approaches for en-route location in uncongested and congested highway networks. | Congestion assumptions can affect en-route location modelling. | Avoid congestion-sensitive optimisation without reliable corridor travel-time data. Verify final DOI/full text before formal citation. |
| Gönül, Duman & Güler (2024), “A comprehensive framework for electric vehicle charging station siting along highways using weighted sum method,” *Renewable and Sustainable Energy Reviews*, 199, 114455, DOI: https://doi.org/10.1016/j.rser.2024.114455 | Expert-weighted criteria and clustering/weighted-sum approach; Edirne–Ankara highway; criteria include service level, traffic density and connection-road proximity. | Highway site suitability has already combined expert weights, service criteria and clustering. | Do not add AHP/weighted scoring merely to appear novel; only screen practical criteria with reliable local evidence. |
| Jovanovic, Bayhan & Bayram (first published 23 Feb 2026), “Optimizing Electric Vehicle Charging Infrastructure on Highways: A MILP Model for Balanced Demand Allocation,” *International Journal of Energy Research*, 2026, 9945830, DOI: https://doi.org/10.1155/er/9945830 | Open-access MILP for highway station location/capacity; allocates OD demand among stations and considers service levels, charger power and demand scenarios; US interstate cases. | Recent work already combines highway location, capacity and balanced OD-demand allocation. | Strong reason not to claim novelty for MILP or station-capacity optimisation. Our traffic-weighted extension remains conditional on data. |

### Synthesis

The international stream can be grouped into four overlapping families:

1. **Network/range coverage:** connect route links while respecting vehicle range (e.g., Yılmaz & Yagmahan).
2. **Flow and behaviour models:** capture OD flows and represent charging choice/range anxiety (e.g., Liu; Zeng et al.).
3. **Multi-criteria highway siting:** rank locations using traffic, service, access and existing infrastructure (e.g., Skaloumpakas et al.; Gönül et al.).
4. **Demand and capacity optimisation:** forecast or allocate flows and jointly select station locations/capacity (e.g., Gulbahar et al.; Jovanovic et al.).

The proposed Karnataka study is primarily an **empirical coverage/accessibility audit**, not a new optimisation model. Its methods should remain simpler and more transparent than these papers unless the local data support more ambitious modelling.

## 4. Indian academic research and adjacent work

| Study | Method / geography | What it establishes | Relevance and boundary |
|---|---|---|---|
| Kalakanti & Rao (2022), “Charging Station Planning for Electric Vehicles,” *Systems*, 10(1), 6, DOI: https://doi.org/10.3390/systems10010006 | Clustering methods and charging-need estimation; real Austin data and a synthetic/greenfield Bengaluru planning area. | Bengaluru has already appeared in charging-station planning literature. | It is not a real-world audit of highway fast-charging records; accurately describe the Bengaluru inputs as synthetic. |
| Roy, Sushma & Yenugula (2025), “Optimized placement of electric vehicle charging stations considering sustainable utility criteria functions: An integrated GIS, MCDM, metaheuristics approach,” *Sustainable Cities and Society*, 134, 106895, DOI: https://doi.org/10.1016/j.scs.2025.106895 | Bhubaneswar smart-city siting using GIS, criteria weighting and metaheuristic optimisation. | Indian urban site-selection research already uses integrated GIS/MCDM/metaheuristics. | Urban siting is not equivalent to highway network continuity. Do not claim GIS-MCDM novelty. |
| Subash & Narmadhai (2025), “Optimal location for electric vehicle charging station using multiobjective assessment method,” *Sustainable Energy Research*, 12, 36, DOI: https://doi.org/10.1186/s40807-025-00184-w | Multi-objective/MCDA location ranking in North Coimbatore. | Indian urban location ranking includes multiple technical and user/site criteria. | Supports delimiting this work to highway segments and route accessibility. |
| Rashmitha, Sushma & Roy (online record in 2026; DOI registered 2024), “A novel multi-criteria framework for selecting optimal sites for electric vehicle charging stations from a sustainable perspective: evidence from India,” *Environment, Development and Sustainability*, DOI: https://doi.org/10.1007/s10668-024-05746-4 | Telangana case; 12 subcriteria, CRITIC and Entropy weighting, GIS suitability, TOPSIS/WASPAS ranking and sensitivity/comparative analysis. | Indian GIS-MCDM site selection is directly established; sensitivity to weights is material. | Not a dedicated route-network audit. The 2026 issue/online date should be checked against the publisher's final citation metadata before submission. |
| Panwar & Sinha (2026), “An integrated spatial framework for electric vehicle charging station deployment to support transport sector decarbonization in India,” *Sustainable Energy, Grids and Networks*, 47, 102448, DOI: https://doi.org/10.1016/j.segan.2026.102448 | GIS-MCDA suitability plus estimated grid-level EV distribution and phased deployment priorities. | Broad Indian spatial deployment frameworks are now emerging. | A current, important comparator; verify the full article and geography before making detailed claims. |
| Sajith & Aswani (published 4 May 2026), “A just energy location framework for equitable and sustainable electric vehicle charging infrastructure planning: techno-economic assessment and policy benchmarking in Kerala,” *Energy Informatics*, 9, 58, DOI: https://doi.org/10.1186/s42162-026-00666-1 | Just Energy Location framework combines spatial/technical optimisation, equitable access/inclusion and participatory governance; techno-economic case for a standalone station in Technopark, Thiruvananthapuram. | Indian charging research is expanding beyond pure distance optimisation to equity, participation and energy-system economics. | Relevant conceptual comparator, but a single-site HRES techno-economic assessment is not a highway corridor inventory or passenger-car route coverage audit. |

### Indian literature synthesis

The Indian academic stream is not empty. It includes:
- clustering and charging-need estimation;
- GIS-based suitability and multi-criteria ranking;
- urban and smart-city location optimisation;
- grid-level deployment prioritisation;
- equity/energy-justice and techno-economic planning.

The defensible distinction is not “India has no EV charging-location studies.” It is the narrower unit and evidence problem: **selected Karnataka highway segments, passenger-car public fast charging, reconciliation of dated government inventories and corridor-specific OMC records, and actual road-network/range access under explicit data-quality constraints.**

## 5. Indian policy and government corridor precedents

| Government/technical work | Verified scope | What it means for the study |
|---|---|---|
| NITI Aayog/GIZ et al., *Status quo analysis of various segments of electric mobility and low carbon passenger road transport in India* (2021/2023 hosted report) | Discusses national charging infrastructure planning and highway spacing/grid criteria; identifies multi-criteria location considerations. | Policy and technical planning criteria already exist; cite the precise edition/page and distinguish older national guidance from Karnataka's later 50 km policy statement. |
| MoRTH/PIB, “Electric Vehicle Charging Stations on National Highways” (24 Jul 2024): https://www.pib.gov.in/PressReleasePage.aspx?PRID=2036276 | Government reported 5,293 EV charging stations established along National Highways in a nationwide state-wise response. | National deployment totals are not corridor accessibility or current status; avoid using aggregate counts to infer Karnataka route coverage. |
| MHI/PIB, “Readiness of Highways and Expressways to Support Electric Vehicles” (2 Dec 2025): https://www.pib.gov.in/PressReleasePage.aspx?PRID=2197548 | Reports OMC installed/commissioned counts and location annexure for four Bengaluru-linked corridors; says corridor-wise data not centrally available and no specific adequacy study had been conducted by the Government at that time. | Core empirical starting point. OMC-only, dated, not a complete public/private inventory. |
| Office of the Principal Scientific Adviser, *India's Priority Corridors for Zero-Emission Trucking* (May 2025): https://efastindia.org/sites/default/files/2025-05/India%E2%80%99s%20Priority%20Corridors%20for%20Zero-Emission%20Trucking.pdf | Freight corridor prioritisation using toll transaction, traffic, goods movement, logistics, surveys and stakeholder evidence; Chennai–Bengaluru is included. | Direct corridor-planning precedent, but freight rather than passenger-car public fast charging. |
| Office of the Principal Scientific Adviser, *RE-Charge Ready Reckoner* (Oct 2026): https://www.psa.gov.in/CMS/web/sites/default/files/2026-10/RE%20charge%20Ready%20reckoner_Final_12-10-2026.pdf | Truck charge-park planning scenarios for Chennai–Bengaluru and Solapur–Vijayapura, using IHMCL toll data and truck energy/charging assumptions. | The same broad corridor has been modelled for freight charging. Explicitly delimit the present passenger-car question; do not claim the first charging infrastructure study on the route. |
| BESCOM/NHAI draft NH-48 pilot proposal (Dec 2022): https://nhev.in/pdf/MESCOP.pdf | Ten tentative toll-plaza locations in Karnataka on Bengaluru–Pune NH-48; proposal for two 120 kW CCS2 chargers at each, subject to joint survey/finalisation. | Planned sites are a comparison layer only. Proposal is not evidence of construction or commissioning. |
| BESCOM EV land aggregator portal: https://evkarnataka.bescom.org/EVPCS/EVCharging.jsp | Facilitates landowners and CPOs and publishes indicative charging layouts. | Useful implementation context, not an operational station/session feed. |

### Important corridor overlap

Chennai–Bengaluru has already appeared in government zero-emission truck corridor and truck charge-park planning. NH-48 also has an earlier BESCOM/NHAI draft toll-plaza proposal. These are not reasons to abandon the ISA corridors; they are reasons to:
- keep the vehicle class explicit (passenger cars);
- compare proposed/planned records with later inventory records rather than call sites new;
- distinguish freight charge parks from public passenger-car fast chargers;
- avoid “first study on this corridor” language.

## 6. Research-gap assessment

### What is already established

- Highway charging station location and range coverage: established internationally.
- Range anxiety, charging choice and heterogeneous range: established internationally.
- Traffic-weighted/flow-capturing and OD-based allocation: established internationally.
- GIS-MCDM and multi-criteria siting: established internationally and in India.
- Indian urban charging-station planning: established, including a Bengaluru synthetic planning case.
- Indian highway/freight corridor planning: established, including Chennai–Bengaluru.
- Indian national and state policy benchmarks: available.

### Candidate gap components

| Candidate component | Evidence from literature | Gap strength for this project |
|---|---|---|
| New generic charger location algorithm | Many existing RCLM, MILP, flow-capturing, MCDM and metaheuristic methods. | **None. Do not claim.** |
| New GIS-MCDM site suitability framework | Multiple Indian and international examples. | **Weak. Do not claim.** |
| Passenger-car intercity range coverage | Existing international models. | **Weak as a method; useful as a local empirical application.** |
| Current empirical audit of public passenger-car fast-charging access on selected Karnataka highway segments | Search identified official OMC corridor records and proposed sites, but no peer-reviewed empirical study matching this exact data-reconciliation + Karnataka passenger-car road-network audit was identified in the targeted search. | **Potentially moderate, but not proven.** |
| Reconciliation of BEE dated inventory with corridor-specific OMC records, status distinctions and source lineage | Government sources expose distinct inventory and OMC records; no matching peer-reviewed corridor audit identified in this targeted search. | **Potentially moderate, subject to raw files and systematic review.** |
| Point-in-time status verification | BEE/CAG history shows status-information challenges; live API availability/access still needs direct testing. | **Potential supporting contribution, not guaranteed until access/observations are obtained.** |
| Priority-gap shortlist based on marginal coverage gain under passenger-car range/compatibility scenarios | Range models and siting studies already do related work; local corridor evidence and transparent baseline comparison may add value. | **Potential applied decision contribution, not algorithmic novelty.** |

### Recommended provisional gap wording

> International research has developed extensive models for highway charging-station location, range-constrained route coverage, driver charging choice and traffic/OD-based siting. Indian studies have applied GIS-MCDM and other approaches to urban and broader spatial charging deployment, while government initiatives have also assessed zero-emission freight corridors, including Chennai–Bengaluru. However, the targeted review did not identify a peer-reviewed empirical audit that reconciles dated national public-charger inventory records with corridor-specific government records to assess passenger-car public fast-charging access on selected Karnataka highway segments using actual road-network distances, distinct installation/commissioning evidence and transparent vehicle-compatible usable-range scenarios. This remains a provisional, geographically and operationally bounded gap; it is not a claim that no prior study exists.

### Conditions before this gap can be defended in a final paper

1. Run reproducible searches in Scopus, Web of Science, TRID, IEEE Xplore and Google Scholar; save exact query strings, date, filters and exports.
2. Backward/forward citation-chain the core highway papers and the most relevant Indian GIS papers.
3. Read full texts of the closest matches, especially Yılmaz & Yagmahan, Liu et al., Zeng et al., Skaloumpakas et al., Gönül et al., Kalakanti & Rao, Rashmitha et al., and the 2026 Indian spatial papers.
4. Search specifically for Karnataka, Bengaluru–Pune, Bengaluru–Mysuru, Bengaluru–Hyderabad, Bengaluru–Chennai, passenger EV, OMC, BEE and highway charger inventory.
5. Inspect raw BEE and MHI annexure records. If they cannot be reconciled or mapped, the proposed empirical gap may not be answerable.
6. Avoid claiming a live-status contribution unless a present-day EV Yatra/CPO interface or a documented spot-check sample actually yields timestamped observations.

## 7. Implications for the ISA methodology

The current ISA baseline is retained unchanged. The literature supports the existing descriptive/spatial case-study design:
- inventory reconciliation and provenance;
- distinct status categories rather than one “operational” flag;
- routable road-network access and station-to-highway distance;
- charger/connector compatibility;
- lower/base/higher usable-range scenarios supported by actual passenger-car specifications;
- gap identification and transparent prioritisation by marginal coverage improvement.

Do **not** add MILP, PSO, AHP, CRITIC, TOPSIS or a complex MCDM layer just to look novel. Use a simple, reproducible coverage-gain ranking unless reliable traffic, OD, land, grid and site-criteria data justify a more elaborate model. Traffic weighting remains conditional on compatible observed counts.

## 8. Annotated core bibliography

1. Sathaye, N., & Kelley, S. (2013). An approach for the optimal planning of electric vehicle infrastructure for highway corridors. *Transportation Research Part E: Logistics and Transportation Review, 59*, 15–33. https://doi.org/10.1016/j.tre.2013.08.003
2. Yılmaz, H., & Yagmahan, B. (2022). Range coverage location model: An optimization model for the charging station location problem in a transportation network to cover intercity travels. *International Journal of Energy Research, 46*(2), 1538–1552. https://doi.org/10.1002/er.7268
3. Skaloumpakas, P., Spiliotis, E., & Sarmas, E. (2022). A multi-criteria approach for optimizing the placement of electric vehicle charging stations in highways. *Energies, 15*(24), 9445. https://doi.org/10.3390/en15249445
4. Liu, H., Li, Y., Zhang, C., Li, J., Li, X., & Zhao, Y. (2022). Electric vehicle charging station location model considering charging choice behavior and range anxiety. *Sustainability, 14*(7), 4213. https://doi.org/10.3390/su14074213
5. Kalakanti, A. K., & Rao, S. (2022). Charging station planning for electric vehicles. *Systems, 10*(1), 6. https://doi.org/10.3390/systems10010006
6. Gulbahar, I. T., Sutcu, M., Almomany, A., & Ibrahim, B. S. K. K. (2023). Optimizing electric vehicle charging station location on highways: A decision model for meeting intercity travel demand. *Sustainability, 15*(24), 16716. https://doi.org/10.3390/su152416716
7. Zeng, X., Xie, C., Xu, M., & Chen, Z. (2024). Optimal en-route charging station locations for electric vehicles with heterogeneous range anxiety. *Transportation Research Part C: Emerging Technologies, 158*, 104459. https://doi.org/10.1016/j.trc.2023.104459
8. Gönül, Ö., Duman, A. C., & Güler, Ö. (2024). A comprehensive framework for electric vehicle charging station siting along highways using weighted sum method. *Renewable and Sustainable Energy Reviews, 199*, 114455. https://doi.org/10.1016/j.rser.2024.114455
9. Roy, S., Sushma, M. B., & Yenugula, M. (2025). Optimized placement of electric vehicle charging stations considering sustainable utility criteria functions: An integrated GIS, MCDM, metaheuristics approach. *Sustainable Cities and Society, 134*, 106895. https://doi.org/10.1016/j.scs.2025.106895
10. Sajith, S., & Aswani, R. S. (2026). A just energy location framework for equitable and sustainable electric vehicle charging infrastructure planning: Techno-economic assessment and policy benchmarking in Kerala. *Energy Informatics, 9*, 58. https://doi.org/10.1186/s42162-026-00666-1
11. Jovanovic, R., Bayhan, S., & Bayram, I. S. (2026). Optimizing electric vehicle charging infrastructure on highways: A MILP model for balanced demand allocation. *International Journal of Energy Research*, 2026, 9945830. https://doi.org/10.1155/er/9945830
12. Rashmitha, Y., Sushma, M. B., & Roy, S. (2026 online/issue metadata to confirm). A novel multi-criteria framework for selecting optimal sites for electric vehicle charging stations from a sustainable perspective: Evidence from India. *Environment, Development and Sustainability*. https://doi.org/10.1007/s10668-024-05746-4

## 9. Batch conclusion

Batch 5 is complete as a targeted literature and gap audit. It materially narrows the novelty claim: the contribution is a local, empirical, reproducible passenger-car corridor assessment and data reconciliation, not a new placement algorithm. The ISA title, problem, objectives and scope remain frozen. The next batch is Batch 6: analytical design and feasibility, including variable-to-source mapping and a core accessibility model versus a conditional traffic-weighted extension.
