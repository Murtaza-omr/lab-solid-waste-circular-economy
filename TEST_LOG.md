# LAB 71 — Test log

المطور مرتضى / Developer Mortada. Builder self-tests 2026-12-31 (local only,
not published). 20-agent test: **12 PASS**, fails below — all fixed and
retested headless/Node 2026-12-31 (fix pass, still not published).

## Passed
- `node --check` on both extracted scripts (2 scripts, 115 input fields).
- Pure-logic Node run of defaults: all 14 KPIs match an independent Python
  calculation exactly (values in PUBLISH_NOTES.md); composition sum = 100.
- Headless DOM simulation (390×844): 14 KPI cards with default values,
  module rows, CSV table/stats (diversion 36.41%), event log entry,
  hero+background canvas 2,008 draw calls over 5 frames (animation v2
  living hero, no touch needed).
- Composition broken to 99% → explicit bilingual banner stating the sum,
  KPIs show — (no NaN); restored → recomputes. Empty input → invalid banner.
- Language toggle AR RTL → EN LTR (English KPI/module labels) → back AR RTL;
  69 data-ar / 69 data-en pairs in static HTML.
- Sabouna panel opens; local live-KPI answer contains computed values;
  general questions POST to the Sabouna assistant endpoint with honest
  failure text (endpoint not called in sim; fetch stubbed offline).
- Strict CSV: 7 malformed variants rejected whole-file (wrong header,
  diverted>tonnes, descending dates, nonexistent 2026-02-30, negative,
  <7 rows, non-numeric); bad CSV rejected in UI; SYNTHETIC sample restores.
- Compost infeasible target (C/N=5) → ok=false, ratio null, outputs —;
  diversion 100% → landfill never-fills state; runoff+ET>100% → leachate
  undefined (—), not clipped.
- CSV + JSON export generated in sim (LAB 71 payload, generation 180).
- Text checks: no API-key field/text, no leftover LAB 70/water terms
  (Hazen/Hardy/Manning/sewer/chlorine), no provider name, footer contact
  @hd34 + both tel: links present, prefers-reduced-motion CSS + JS present.

## Not tested
- Real iPhone/browser rendering, live Sabouna endpoint reply, GitHub Pages
  (not published by builder).

## 20-agent test — fails and fixes (2026-12-31 fix pass)
12 PASS; reported fails fixed, each reproduced-then-verified:
1. MRF capture numerator included recovered Other (>100% possible) →
   target streams only both sides; defaults capture 73.17%
   (54.00/73.8), circularity 41.45/100 (displayed 41.5). Equations,
   prose, KPI/publish docs updated; max-case capture = 100%.
2. Composition sum 100.01 (Other=18.01) rejected by floating error →
   tolerance 0.01+1e-9; 100.01 passes, 101 still rejected with banner.
3. Compost carbonA=0/nitrogenA=0 produced NaN and wiped dashboard →
   scoped Module-4 infeasible/undefined C/N only, other KPIs live, no
   NaN anywhere. Both feedstocks exactly at target → feasible any-ratio,
   shown r=0 with explicit label (mix C/N check = target).
4. Animation: setupCanvas no longer reassigns canvas width/height when
   unchanged (verified assignment count); reduced-motion: Sabouna eyes
   don't follow pointer, language toggle redraws the static hero.
5. Sabouna dialog focus: open → input focused; close via ×, Escape or
   toggle → focus returns to sabBtn (all verified in DOM sim).
6. Units/currency: generic currency explicit on all money rows, Sabouna
   answers and export keys (collection, MRF revenue, EPR); CSV mean/
   rolling relabelled per record / 7-record (rows, chart, table header,
   Sabouna, export keys) since dates need not be consecutive; regression
   slope t/day per day, intercept t/day; cohortYears non-integer (20.5)
   explicitly rejected, never rounded; adaptive fmt — small nonzero
   never shows 0.000/0 (e.g. 1e-9 → 1.000e-9); thermal vs electric
   distinguished MW_th/MWh_th vs MW_e/MWh_e (Chart 8, AD heat, rows,
   Sabouna, export keys).
7. CSV strict: tonnes/diverted capped at 1,000,000,000 t/record with
   explicit bilingual rejection (at-cap file analyses, sums finite);
   years 0001–0099 accepted literally via setUTCFullYear (0001-01-01 and
   0099-12-31 verified; 0099-02-30 still rejected); pasting the exact
   synthetic sample back + Analyse restores source=SYNTHETIC label.

## Fix-pass retest
- `node --check` equivalent on both extracted scripts: OK.
- Pure-logic Node: defaults capture 73.1707%, circularity 41.4512/100;
  compost zero-A and both-at-target cases; fmt adaptive cases; CSV cap,
  ancient years, sample stats (mean 185.43 t/record, rolling7 189.54
  t/record, slope 1.5196 t/day/day, intercept 175.55 t/day, R² 0.7321).
- Headless DOM sim (reduced-motion on): default KPIs incl. circularity
  41.5; 100.01 pass / 101 reject / restore; compost zero scoped (banner
  off, KPIs live) and any-ratio label; cohortYears 20.5 banner; Sabouna
  focus open/×/Escape/toggle; eyes static under reduced motion; language
  toggle redraws hero and switches rows/Sabouna to currency, MW_th/MW_e,
  t/record labels; synthetic paste-back restores SYNTHETIC; JSON+CSV
  export keys carry currency/per-record/intercept units; setupCanvas
  assigns size once until dimensions change. No regressions observed.
