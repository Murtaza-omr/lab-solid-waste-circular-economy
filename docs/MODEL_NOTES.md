# LAB 71 — Model notes / ملاحظات النموذج

المطور مرتضى / Developer Mortada · Developer: MURTAZA

Educational only — not landfill design/permitting, not certified LCA, not
construction. تعليمي فقط.

## Equations
1. Generation: `M=P·g/1000` t/day; `P_future=P(1+r)^n`; diverted/residual by
   user diversion %; stream masses from editable composition that must sum
   to exactly 100% (0.01 tolerance) — invalid sum shows an explicit error,
   KPIs show —, **never silently normalised**. Dry mass and loose volume
   from user moisture/density.
2. Collection: `trips=ceil(M/(truckCap·payload%))`,
   `trucks=ceil(trips/tripsPerTruck)`, fuel/crew/cost from user prices,
   wages and generic currency units (**not market prices**). Container
   capacity is a capacity check only. Transfer loads/haul km likewise.
3. MRF: input split by Module 1 composition; per-material user recovery
   rates and prices (may be negative); capture efficiency **defined here**
   as recovered target materials ÷ target-material mass in input, with
   "other" excluded from **both** numerator and denominator (so ≤100%;
   defaults 54.00/73.8 = 73.17%). Revenue in generic currency/day.
4. Composting: wet mix ratio solved algebraically,
   `r=B/A=(T·nA−cA)/(cB−T·nB)` with `c=(1−m)C_dry`, `n=(1−m)N_dry`;
   no positive ratio ⇒ explicit infeasible state, outputs — (scoped to
   Module 4 only; other KPIs keep working). Zero nitrogen ⇒ C/N undefined
   (Module 4 only, never NaN). Both feedstocks already at target ⇒ any
   ratio is feasible, shown as r=0 with an explicit label. O₂/air demand
   is a **labelled simplified** factor model (air 23.2% O₂ by mass,
   1.2 kg/m³, user utilisation), not aeration design. Area from daily
   volume × retention ÷ height × aisle factor.
5. Anaerobic digestion: `VS=feed·TS%·VS_TS%`, `CH₄=VS·BMP` (**user BMP**),
   energy at approx. methane LHV 9.97 kWh/m³ and user efficiencies;
   digestate ≈ feed − destroyed VS (**simplified**, ignores water/gas).
   Electricity is labelled kWh_e/MWh_e/MW_e and CHP heat kWh_th/MWh_th.
6. Landfill: capacity `A·depth·usable/(1+coverRatio)·ρ_compact`; life from
   geometric residual series (never-fills state stated). Liner leakage
   `q=k(head+thickness)/thickness` is a **very simplified equivalent-Darcy**
   model — not geomembrane-defect leakage, not design/permitting. Leachate
   `rain·(1−runoff−ET)·activeArea` is a **simplified water balance**;
   runoff+ET>100% ⇒ undefined (—), never clipped.
7. Landfill gas: LandGEM-style cohorts `Q=Σ k·L₀·M·e^(−k·age)` at mid-year
   ages (cohort count must be an integer — non-integers are explicitly
   rejected, never silently rounded); **user k, L₀, GWP** (lab imposes no GWP horizon); CH₄ density
   0.717 kg/m³ approx. Not measurement, not an official inventory.
8. Waste-to-energy: composition-weighted LHV from **user per-stream LHV**;
   `P_net[MW_e]=P_th[MW_th]·η_boiler·η_turbine·(1−parasitic)` (thermal
   MW_th/MWh_th kept distinct from electric MW_e/MWh_e in rows, charts,
   Sabouna answers and export keys); fossil CO₂ from a user
   factor. Not plant design or stack assessment.
9. LCA-lite: avoided CO₂e = MRF recovered × **user factors**, stated
   partial boundary minus collection-fuel CO₂ and landfill fugitive CO₂e —
   **NOT certified LCA**, not ISO 14040/44 conformant. Circularity index
   **defined only in this lab**: `0.4·diversion+0.3·capture+
   0.2·recycledContent+0.1·reuse`. EPR fee from user placed-on-market,
   fee and eco-modulation (generic currency/yr and currency/capita/yr;
   all money outputs — collection, MRF revenue, EPR — carry explicit
   generic-currency units in rows, Sabouna answers and export keys).
10. CSV: exact header `date,tonnes,diverted_tonnes`; valid ascending unique
    YYYY-MM-DD dates (years 0001–0099 accepted literally), finite numbers
    ≥0 and ≤1,000,000,000 t/record (explicit sanity cap), diverted≤tonnes,
    7–5000 rows; any bad row rejects the whole file with a bilingual
    reason, **no silent fixes**. Dates need not be consecutive, so mean and
    7-record rolling averages are **per record (t/record)**, not per day;
    OLS regression of tonnes [t/day] vs days since first date gives slope
    [t/day per day], intercept [t/day] and R². Built-in sample is
    **SYNTHETIC**, labelled in UI and exports; pasting the exact sample
    back and analysing restores the synthetic source label.

## Limits
All composition/prices/factors are user inputs, not measurements. No
seasonality, moisture-dependent LHV correction, gas migration, slope
stability, odour, traffic, or regulatory checks. Always verify with a
licensed engineer, measured composition/site data and local standards.

## References
Tchobanoglous & Kreith, *Handbook of Solid Waste Management*; US EPA LandGEM
documentation (style only); Haug, *The Practical Handbook of Compost
Engineering*; Angelidaki et al., anaerobic digestion/BMP literature;
ISO 14040/14044 (conceptual only); Christensen (ed.), *Solid Waste
Technology and Management*.
