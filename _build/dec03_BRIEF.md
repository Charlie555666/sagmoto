# BRIEF — 2026-12-03 batch (20 articles) for sagmoto-trucks.com/blog

You are writing **5 English B2B articles** for a Chinese heavy-truck exporter's blog (SAGMOTO brand).
Audience: overseas fleet owners, dealers, importers. Tone: technical, specific, commercially useful.
No hype, no "in today's fast-paced world", no "as we wrote before". Push SAGMOTO as the brand throughout.

## Hard rules

1. **Model whitelist — only these 14:** X3s, E3, E3 MAX, X6, X6s, X7, X9, X9s, E9, i9, E1st, Z3, X5, i5.
   **NEVER** write E5, E6, E7, X4, X8, i6, i7, Z5 or any other model code. Comparisons may only be
   whitelisted-model vs whitelisted-model, or vs a *real* competitor (SHACMAN X3000, Dayun, Golden Dragon,
   Isuzu, FAW, HOWO, Scania, Volvo, DAF, JAC, Foton, Sitrak, Beiben, Tatra, etc.). A banned model anywhere
   in the file fails the whole batch. "SHACMAN X3000" is a REAL legacy platform (it is the basis of the
   X3s page) and is allowed only as a comparison baseline — never as a SAGMOTO model.
2. **Length: 1700–1880 words** in the `body` string (target ~1780). The generator prints word counts —
   if it prints `WC!`, adjust and regenerate. Body must be >=1500 words after tag-stripping.
3. **Every article needs:** >=2 `<table>` (each with a `<tr><th>` header row), >=2
   `<div class="key-point">…</div>` boxes, 8–12 `<h2>` sections, and 1–2 internal keyword links
   (exact anchor text from the table below) inside ordinary paragraphs.
4. **No CJK characters anywhere. No non-ASCII in slug/title/desc.**
   No image placeholders, no "TODO". Hedge market stats with "industry estimates", "typical",
   "in most export markets" — never present an invented figure as an official statistic.
5. **Don't claim certifications or emissions compliance the trucks don't have.** Say "engine options
   that can be calibrated to the emission standard your market requires" instead.
6. **No duplicated sentences across articles** — a site-wide dup-sentence check runs and fails the
   batch. Write each article from scratch; never reuse a boilerplate paragraph. Also avoid reusing
   sentences from earlier batches (the checker compares against all 1319 existing articles).
7. `desc` must be **148–158 chars**, unique, with no double quotes inside. `title` 55–78 chars.
   Every title must contain a concrete model code or a market name (GEO question titles excepted).
8. Article HTML goes inside the Python `body` string: `<p>`, `<h2>`, `<h3>`, `<ul><li>`, `<table>`.
   All figures in tables must be plausible and internally consistent.
9. **Close every `<div class="key-point">` with `</div>`** (NOT `</p>` — a previous batch failed on this).

## How to produce the files

Copy this skeleton into `_build/gen_20261203_pN.py` (N = your part number), then run
`C:/Users/69498/.workbuddy/binaries/python/versions/3.13.12/python.exe _build/gen_20261203_pN.py`
from the repo root `C:/Users/69498/WorkBuddy/20260605101515/sagmoto-repo`:

```python
# -*- coding: utf-8 -*-
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from bloggen_lib import run

ARTS = []
ARTS.append(dict(
    slug="...",
    title="...",
    category="Market Analysis",  # Market Analysis / Product Deep Dive / Comparison Guide /
                                 # Buying Guide / Industry Application / Maintenance / Buyer Guide
    desc="...",                  # 148-158 chars
    keywords="SAGMOTO X9, ...",  # 5-7 comma-separated terms
    read=9,                      # 8-11
    body="""
<p>...</p>
<h2>...</h2>
<table>
<tr><th>Parameter</th><th>Value</th><th>Why it matters</th></tr>
<tr><td>...</td><td>...</td><td>...</td></tr>
</table>
<div class="key-point"><strong>Key point:</strong> ...</div>
""",
    cta_head="Short question to the buyer",
    cta_text="Two sentences telling them what to send us (payload, route, body type) and what we reply with.",
))
# ... 5 articles total
run(ARTS)
```

`bloggen_lib.py` already has DATE=2026-12-03. For the 2 GEO articles (PART 4 only), also pass
`faq=[("question","answer"), ... 5 tuples]` — `build()` will append the
`<h2>Frequently Asked Questions</h2>` block AND the FAQPage JSON-LD automatically.

Do **not** touch `blog/index.html`, `sitemap.xml`, or other articles. Do not run git.

## Internal links — use the EXACT anchor text AND exact href

| anchor text (must match exactly) | href |
|---|---|
| SHACMAN X3000 heavy duty truck full specs | `../x3s.html` |
| SAGMOTO dump truck models 6x4 8x4 | `../zxc.html` |
| SAGMOTO tractor trucks prime mover | `../qyc.html` |
| SAGMOTO cargo truck flatbed box stake | `../zhc.html` |
| E1st flagship tractor truck 560HP | `../e1st.html` |
| Z3 tractor truck 520HP Cummins M13 | `../z3.html` |
| SAGMOTO new energy electric trucks | `../new-energy.html` |
| SAGMOTO off-road 4x4 mining trucks | `../off-road-4x4.html` |
| authorized heavy truck distributor verification | `../authorized-heavy-truck-distributor-china.html` |
| China heavy truck export data 2026 | `china-heavy-truck-export-data-2026.html` |

**CRITICAL path rule:** the 9 money pages (x3s/zxc/qyc/zhc/e1st/z3/new-energy/off-road-4x4/
authorized-heavy-truck-distributor-china) live in the repo ROOT → use `../`.
The one data-cluster article `china-heavy-truck-export-data-2026.html` lives INSIDE blog/ →
same-directory link with NO `../`. Getting this wrong fails the link check.
Never link to `x9s.html` or `e3max.html` — those pages do not exist.
Every article needs at least ONE `../`-prefixed internal link in the body (the verifier requires it).

## Spec anchors (keep consistent with the rest of the site)

| Model | Engine / output | Torque | Transmission | Notes |
|---|---|---|---|---|
| X3s | Weichai WP12.430E50, 430 HP | 2,100 Nm | Fast 12-speed | 6x4 tractor, 3.7–4.1 final drive, SHACMAN X3000 platform |
| E3 | Yuchai YCS04 / WP6 / ISB6 class, 245 / 270 / 300 HP | 960–1,250 Nm | 6–8 speed | 4x2 or 6x4, Hande STR-13 axles (13 t single, 26 t tandem) |
| E3 MAX | Weichai WP12.460–520, ISZ540 option | 2,300–2,400 Nm | Fast 12JSD200T (2,000 Nm rated) | 6x4 tractor |
| X6 | Cummins ISM11E5 440 HP; ISD ~210 HP light | 2,100 Nm; 800–950 Nm light | ZF 16S / Fast 8-speed | 4x2, 6x4, 4x4; payload 9–16.5 t |
| X6s | Weichai WP12.480, 480 HP | 2,200 Nm | Fast 12JS160TA / 12JZ160 AMT | 6x4, ~45 t GVW tipper duty |
| X7 | Yuchai YC4D160-180 / YC4E210 | 700–1,300 Nm | 8–9 speed | 4x2 medium, flexible body |
| X9 | Weichai WP13, 550 HP | 2,550 Nm | 12-speed / AMT | 6x4 flagship tractor, ~49 t combination |
| X9s | Weichai WP10H, 400–540 HP | 1,900–2,500 Nm | 12-speed | 6x4, construction / port / mining |
| E9 | Yuchai YC4FA115-130 / YC4D130-160 HP | 400–600 Nm | 6-speed | 4x2 light truck, front disc brakes |
| i9 | 280 kW PMSM, 131 kWh LFP | 2,000 Nm | single-speed | 4x2 electric tractor, port drayage |
| E1st | 560 HP | 2,600 Nm | 12-speed AMT | 6x4 flagship tractor |
| Z3 | Cummins M13, 520 HP | 2,460 Nm | Eaton 12-speed AMT | 6x4 long-haul tractor, hydraulic retarder option |
| X5 | Cummins / Yuchai 180–240 HP | 700–1,000 Nm | 6–8 speed | 10–18 t GVW, 4x2 / 6x4 cargo |
| i5 | 160 kW PMSM, 100 kWh LFP | 1,050 Nm | single-speed | 7.5–12 t GVW urban electric |

Company facts: Shaanxi Fenghan Trading Co., Ltd., Xi'an, Shaanxi, China; WhatsApp +86 15319431311;
sales@fenghan-trade.com. CTA already has the wa.me link in the template.

---

# PART 1 (gen_20261203_p1.py) — 4 Market Analysis + 1 Deep Dive

### 1. `x5-st-kitts-market`
- title: `SAGMOTO X5 in St Kitts and Nevis: 10-18 t Cargo Trucks for Island Fleet`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: St Kitts and Nevis — a two-island Caribbean federation, sugar-estate heritage now tourism and
  services led, Basseterre as main port and capital, narrow winding roads through volcanic terrain on
  St Kitts, flat coastal ring on Nevis, hurricane season exposure, imported aggregate and construction
  material, small private fleets. X5 180–240 HP, 700–1,000 Nm, 10–18 t GVW, 4x2/6x4 for flatbed, box and
  stake bodies. Cover: why a medium 4x2 suits the island road geometry, gradient and torque reserve on
  the island's interior climbs, hurricane-season emergency duty and debris clearance, salt-air corrosion
  and underbody protection, tropical heat and cooling margin, fuel quality and filtration, port handling
  and consolidation into shared container shipments, long sea lead time and a sized parts float,
  insurance and duty considerations (hedge as "confirm locally"). Keep it a market-condition piece, NOT a
  purchase checklist. This is NOT a St Kitts version of other Caribbean pieces already published —
  write fresh, specific island facts only.
- Two tables: (a) island duty/condition → X5 spec fit, (b) landed-cost and operating-cost components.

### 2. `e9-saint-vincent-market`
- title: `SAGMOTO E9 Light Trucks in Saint Vincent and the Grenadines`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Saint Vincent and the Grenadines — a volcanic main island plus a chain of small Grenadine
  islands, Kingstown as the port capital, banana and root-crop agriculture, steep terrain from the
  volcano, frequent heavy tropical rain, inter-island distribution by small boats from Kingstown,
  limited roads on the Grenadines. E9 4x2 light truck (YC4FA115-130 / YC4D130-160 HP, 400–600 Nm,
  6-speed, front disc brakes) for farm collection, retail distribution, construction material and
  boat-terminal shuttle. Cover: steep-grade brake duty and why front disc brakes matter on repeated wet
  descents, short high-cycle delivery loops, body flexibility (box, flatbed, dropside), corrosion from
  salt spray and volcanic humidity, cooling in traffic-free but hot conditions, water crossings and
  sealed electrics, parts lead time and dealer distance, shipment consolidation. Hedge duty/tax rules as
  "confirm locally". Market-condition piece, not a checklist.
- Two tables: (a) terrain/duty → E9 spec fit, (b) indicative operating-cost lines.

### 3. `x6-cayman-market`
- title: `SAGMOTO X6 in the Cayman Islands: Medium Trucks for Construction and Utilities`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Cayman Islands — three low-lying islands (Grand Cayman, Cayman Brac, Little Cayman), George
  Town as the financial-services capital, continuous high-end construction and condo development, strict
  vehicle import and registration regime (hedge: "confirm current import duty and vehicle licensing
  rules"), high humidity and salt spray, hurricane exposure, everything imported by sea through George
  Town. X6 4x2/6x4 (Cummins ISM11E5 440 HP, 2,100 Nm; ZF 16S / Fast 8-speed, payload 9–16.5 t) for
  construction supply, aggregate distribution, utility and landscaping fleets. Cover: why build quality
  and corrosion protection earn their cost in a marine climate, payload discipline in a market with
  road-weight enforcement, small-island dealer economics and parts planning, containerised shipping and
  port handling, insurance context, resale in a small market. Hedge all regulatory specifics.
- Two tables: (a) duty → X6 configuration, (b) 5-year ownership-cost lines (industry estimates).

### 4. `e3-turks-and-caicos-market`
- title: `SAGMOTO E3 in Turks and Caicos: 245-300 HP Trucks for Resort Construction`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Turks and Caicos — low limestone archipelago southeast of the Bahamas, Providenciales as the
  tourism and construction centre, constant resort development and condo construction, Grand Turk as
  the capital, imported aggregate and no local heavy manufacturing, hurricane season, flat sandy terrain
  with soft shoulders. E3 245–300 HP, 960–1,250 Nm, Hande STR-13 axles (13 t single / 26 t tandem),
  4x2 or 6x4, 6–8 speed for construction supply, aggregate, landscaping and resort services. Cover:
  4x2 vs 6x4 on soft sandy shoulders and unpaved site tracks, heat and dust with limestone grit, salt
  spray, stop-start site shuttle duty and clutch wear, fuel quality and filtration, shipping via
  container and consolidation, parts lead time and a dealer-free operating environment, staffing and
  driver training. Hedge rules. Market-condition piece.
- Two tables: (a) duty → chassis fit, (b) landed-cost build-up components.

### 5. `x9-viscous-fan-drive-deep-dive`
- title: `X9 Viscous Fan Drive: Cooling Control on a 550 HP Weichai WP13`
- category: `Product Deep Dive` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: X9 6x4 flagship tractor (Weichai WP13 550 HP, 2,555 Nm, 12-speed / AMT, ~49 t combination).
  Component physics deep dive on the viscous fan drive: what a viscous coupling does (silicone fluid
  shear transmits torque from pulley to fan; engagement is proportional to temperature, not binary),
  the bimetallic/membrane control valve and air-side sensing, fan engagement temperature thresholds and
  hysteresis (describe as "typical, confirm against the current service manual"), why free-wheeling the
  fan at cruise saves measurable power and fuel on a 550 HP engine (a engaged fan can absorb tens of kW),
  ram air vs fan air at highway speed, heat rejection scaling with 550 HP and charge-air cooling load in
  hot climates, slippage and fluid degradation over life, symptoms of a locked-on fan (fuel penalty,
  noise, over-cooling) vs a never-engaging fan (temperature climb under load, derate), belt and bearing
  wear, dust clogging of the radiator stack confusing the control loop, diagnosis (infrared temperature
  across the coupling, spin test cold, watching fan speed vs coolant temperature), service life and
  replacement considerations. Physics-and-selection piece, not a generic cooling service manual (a
  radiator maintenance article already exists on the site — mention it not at all, stay in-lane).
- Two tables: (a) fan-drive state → power cost → symptom, (b) symptom → likely cause → check.

---

# PART 2 (gen_20261203_p2.py) — 3 Deep Dive + 2 Comparison

### 6. `x7-injection-pump-deep-dive`
- title: `X7 Fuel Injection Pump: Deep Dive on Yuchai Common-Rail Metering`
- category: `Product Deep Dive` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X7 4x2 medium chassis (Yuchai YC4D160-180 / YC4E210, 700–1,300 Nm, 8–9 speed). Component
  deep dive on the high-pressure fuel injection pump of a common-rail medium-duty diesel: the CP3-style
  (or equivalent) high-pressure pump, metering valve and volumetric control, inlet metering vs outlet
  metering and why pump power draw matters on a 160–210 HP engine, rail pressure vs engine demand maps,
  injection pressure and its effect on atomisation, noise (pilot injection) and smoke, pump lubrication
  by fuel itself and why fuel lubricity matters, water and particulate contamination as the top pump
  killers, gear-drive timing and backlash symptoms, CP pump life expectations in dusty medium-duty work,
  symptoms of pump wear (long crank, rail-pressure deviation codes, black smoke, power loss, fuel in
  oil), diagnosis with rail-pressure actual vs demand, and why a contaminated-fuel event often means
  pump AND injectors, not just a filter change. Physics-and-failure analysis, not a repair manual (an
  injector-nozzle maintenance article already exists for another model — do not duplicate its
  content; stay on the pump).
- Two tables: (a) pump subsystem → function → failure sign, (b) symptom → likely cause → check.

### 7. `e1st-engine-oil-pump-deep-dive`
- title: `E1st Engine Oil Pump: Sustaining 560 HP Bearing Oil Film`
- category: `Product Deep Dive` | link: `E1st flagship tractor truck 560HP` → ../e1st.html
- Content: E1st 6x4 flagship tractor (560 HP, 2,600 Nm, 12-speed AMT). Component deep dive on the
  engine oil pump: why bearing film thickness at 2,600 Nm and high specific load makes oil pressure a
  structural parameter, gear-pump vs variable-displacement designs and the parasitic-power saving of
  demand-based pressure, pressure regulating valve and relief valve function, oil viscosity grade and
  its effect on pressure at hot idle vs cold crank, oil temperature windows, aeration from overfill,
  extended drain intervals and shear-down of viscosity, bypass filtration vs full-flow, contamination
  (soot thickening in long idle hours, fuel dilution in short cycles), pressure sensor accuracy and
  gallery pressure vs pump outlet pressure, symptoms of pump wear (low hot-idle pressure, gauge reading
  below spec, bearing noise, low-pressure shutdown events), diagnosis (mechanical gauge test, pressure
  vs rpm curve), pickup screen clogging from sludge, and why oil specification discipline decides pump
  and bearing life. Physics piece; not a service-list article.
- Two tables: (a) pump subsystem → function → failure sign, (b) operating condition → oil system risk
  → mitigation.

### 8. `x5-camshaft-deep-dive`
- title: `X5 Camshaft and Valve Train: Engineering Behind 180-240 HP Duty`
- category: `Product Deep Dive` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X5 cargo truck (Cummins / Yuchai 180–240 HP, 700–1,000 Nm, 6–8 speed, 10–18 t GVW).
  Component deep dive on the camshaft and valve train: what the cam profile controls (valve events,
  overlap, duration) and why low-end torque for a loaded cargo truck is a cam design decision, camshaft
  bearings and journals, flat tappet vs roller follower friction and wear, valve spring harmonics and
  float at governed rpm, pushrod flex, rocker arm geometry and valve tip wear, lash adjustment intervals
  and what growing lash tells you, wear mechanisms (scuffing from oil film breakdown, spalling,
  abrasive contamination), the effect of poor air filtration on valve train wear (silica in the intake),
  symptoms (tappet noise on cold start that persists, loss of compression, misfire, uneven idle),
  diagnosis (lash measurement, leak-down), and why cam replacement is an engine-out decision on a
  mid-life truck. Engineering piece, not a how-to.
- Two tables: (a) valve train component → function → wear sign, (b) symptom → likely cause → check.

### 9. `e1st-vs-daf-xf-comparison`
- title: `SAGMOTO E1st vs DAF XF: 560 HP Flagship Tractor Comparison`
- category: `Comparison Guide` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: E1st (560 HP, 2,600 Nm, 12-speed AMT, 6x4 flagship tractor) vs DAF XF (a real European
  flagship tractor; describe the common XF 530/560-class with PACCAR MX-13 530–560 HP, 2,500–2,600 Nm
  class, 12-speed TraXon-type AMT — hedge competitor figures as "segment-typical, confirm current
  spec"). Compare rated output and torque, transmission and AMT calibration, cab comfort and bunk,
  tare and payload discipline, fuel economy on long haul (industry estimates), service network and
  parts cost — be honest that DAF has a dense European dealer network while a Chinese export flagship
  is serviced through an authorised distributor and a parts float, purchase price and capital cost,
  residual value in different markets, spec flexibility for hot and dusty climates, and the case for
  each by duty cycle and geography. Do not disparage either brand. Include "choose E1st if…, choose the
  XF if…" and a decision checklist.
- Two tables: (a) spec comparison, (b) duty/geography fit matrix.

### 10. `x9s-vs-scania-r450-comparison`
- title: `SAGMOTO X9s vs Scania R450: Heavy Tractor Buying Comparison`
- category: `Comparison Guide` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: X9s 6x4 (Weichai WP10H, 400–540 HP, 1,900–2,500 Nm, 12-speed; construction / port / mining
  duty) vs Scania R450 (a real European heavy tractor; DC13 450 HP / 2,350 Nm class, Opticruise AMT,
  R-cab — hedge competitor figures as "segment-typical, confirm current spec"). Compare output and
  torque curves for heavy combination work, transmission and AMT, axle configurations and 6x4 vs 6x2
  convention in different regions, cab and driver comfort for construction and port duty, tare and
  payload, fuel consumption (industry estimates), maintenance interval philosophy and parts cost
  difference, purchase price positioning, durability in dusty construction and port work, and the
  total-cost-of-ownership case over 5 years in a market with limited European dealer coverage. Do not
  disparage. Include "choose X9s if…, choose the R450 if…" and a decision checklist.
- Two tables: (a) spec comparison, (b) 5-year ownership cost lines (industry estimates).

---

# PART 3 (gen_20261203_p3.py) — 2 Buying Guide + 3 Industry Application

### 11. `x6s-dominica-buying-guide`
- title: `Importing the X6s Tipper to Dominica: Buying and Shipping Guide`
- category: `Buying Guide` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: Dominica — mountainous volcanic "nature island", Roseau as capital, Douglas–Charles and
  Woodbridge Bay ports, road network damaged and rebuilt after past hurricanes (describe infrastructure
  recovery as ongoing works, factual and neutral), heavy rainfall and landslides, narrow steep roads,
  aggregate and construction demand. Buying/import checklist for the X6s 6x4 tipper (Weichai WP12.480,
  480 HP, 2,200 Nm, Fast 12JS160TA / 12JZ160 AMT, ~45 t GVW tipper duty). Step-by-step: define duty
  and body volume; confirm axle load and road rules locally (roads are steep and narrow — a 6x4 with
  correct ratio); specification annex (engine, gearbox, axle ratio, body, brake spec, tropical cooling,
  sealed electrics); documents (proforma invoice, commercial invoice, packing list, bill of lading,
  certificate of origin, any pre-shipment inspection); containerised vs Ro-Ro shipping to the Eastern
  Caribbean; insurance; duty and taxes (confirm locally); pre-delivery inspection; parts float sized
  for sea lead time; warranty at a distance; operator training on steep loaded descents. This is a
  purchase/import checklist, DISTINCT from the market-analysis pieces in Part 1.
- Two tables: (a) landed-cost build-up template, (b) import step → document → indicative timing.

### 12. `i9-depot-charging-setup-buying-guide`
- title: `Setting Up Depot Charging for the SAGMOTO i9: Importer's Planning Guide`
- category: `Buying Guide` | link: `SAGMOTO new energy electric trucks` → ../new-energy.html
- Content: i9 4x2 electric tractor (280 kW PMSM, 131 kWh LFP, 2,000 Nm, single-speed, port drayage).
  A planning checklist for the infrastructure side of importing electric tractors — often the part that
  delays deployment: duty-cycle modelling first (routes, km/day, tonnes moved, dwell time), whether
  131 kWh fits the daily loop with margin, choosing AC overnight charging vs DC opportunity charging
  and what each demands of the depot, grid connection capacity and the utility conversation (upgrade
  lead times can exceed truck lead times), charge management and load balancing across multiple trucks,
  cable and connector standards, mounting and siting of chargers, safety and earthing, battery thermal
  management in hot climates and its parasitic draw, charge-time maths (how many hours at what power),
  cost model (electricity tariff vs diesel, hedge as "confirm tariff locally"), and a staged rollout
  plan. Infrastructure planning piece tied to a real SAGMOTO model.
- Two tables: (a) charging option → depot requirement → indicative cost band, (b) rollout stage →
  action → dependency.

### 13. `x5-motorcycle-atv-transport-application`
- title: `X5 Motorcycle and ATV Transport: Dealer Delivery Fleet Application`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X5 10–18 t GVW cargo chassis (180–240 HP, 700–1,000 Nm, 6–8 speed, 4x2/6x4) as the base
  for motorcycle, scooter and ATV dealership delivery trucks — rail-frame delivery bodies with
  wheel-guides and securing points, loading ramps and ground clearance, two-level racking to double
  density, straps and soft loops protecting finishes, mixed consignments of crated and assembled units,
  multi-drop dealer routes and city access, tare budget and how many units per load (worked examples:
  12–20 motorcycles or 6–8 ATVs on a typical body, present as indicative), damage prevention during
  transit, weather protection, body-builder interface, PTO-free simple build, and operating economics
  vs a rigid box. This is DISTINCT from existing car-carrier articles (those are tractor + trailer
  multi-car decks); keep it medium rigid-truck dealership delivery only.
- Two tables: (a) body feature → function → spec consideration, (b) load example → securing method →
  indicative unit count.

### 14. `x7-yard-spreader-application`
- title: `X7 Yard Spreader Trucks: Depot and Compound Dust Control`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X7 4x2 medium chassis (Yuchai YC4D160-180 / YC4E210, 700–1,300 Nm, 8–9 speed) as a yard /
  compound spreader — spreading sand, gravel dust or aggregate for dust control on port yards, mine
  haul-road maintenance, industrial compound and depot grounds. Cover: spinner-disc spreader body and
  PTO or hydraulic drive, calibrated application rate and spreading width, material flow and bridging
  in humid climates, gate control and cab operation, low-speed precision duty vs road winter service
  (explicitly note this is NOT a municipal road salt-spreader piece — the framing is yard, haul-road
  and compound maintenance), axle-load budget with a loaded body, dust exposure and sealed cab filters,
  PTO duty cycle on the Yuchai 4-cylinder, tyres for unpaved yards, wash-down and corrosion, service
  cadence. Application piece.
- Two tables: (a) spreader system → chassis requirement, (b) duty cycle → application rate → service
  cadence (indicative).

### 15. `x6s-transit-mixer-application`
- title: `X6s Transit Mixer Chassis: Spec for 6x4 Concrete Delivery`
- category: `Industry Application` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: X6s 6x4 (Weichai WP12.480, 480 HP, 2,200 Nm, Fast 12JS160TA / 12JZ160 AMT, ~45 t GVW) as
  a transit (truck-mounted drum) mixer chassis. Cover: drum volume and tare budget (a 10–12 cubic-metre
  drum class, present as indicative), the frame loading pattern of an offset rotating drum vs a tipper
  body and why frame reinforcement and mounting sub-frame design differ, PTO or independent
  hydraulic-drive drum rotation and its duty cycle, torque reserve when climbing loaded to a pour site
  while drum rotates, centre of gravity and rollover risk on site turns, wash-out water tank and
  chute layout, agitating speed vs travel speed, slump and delivery-time discipline, stop-start clutch
  and brake wear, drum maintenance and hydraulic circuit care, ready-mix plant cycle economics
  (industry estimate framing), and what to confirm with the body builder. This is DISTINCT from
  existing concrete-mixer articles on other models and from tipper articles — stay on the X6s mixer
  chassis engineering and duty.
- Two tables: (a) mixer system → chassis requirement, (b) duty cycle → component stress → mitigation.

---

# PART 4 (gen_20261203_p4.py) — 3 Maintenance + 2 GEO

### 16. `x6-wheel-bearing-maintenance`
- title: `X6 Wheel Bearing Maintenance: Hub Care for 9-16.5 t Cargo Duty`
- category: `Maintenance` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X6 cargo truck (Cummins ISM11E5 440 HP, 2,100 Nm, 4x2/6x4/4x4, payload 9–16.5 t).
  Maintenance piece on wheel bearings and hubs: tapered roller bearing loading (preload vs end-play,
  typical values "confirm against the current service manual"), grease vs unit hub designs, why
  water crossing and pressure washing push water past seals, seal lip integrity and the damage of
  blow-gun washing around hubs, adjustment procedure logic (torque to seat, back off, final torque,
  drift key alignment), symptoms of failure (heat, hum that changes with cornering, play at 12/6
  o'clock, grease on the inner rim), hub temperature as a monitoring signal (infrared gun, typical
  operating band indicative), bearing damage patterns (spalling, brinelling, electrical etching,
  contamination greying), lubricant choice for hot and dusty export markets, spare strategy for remote
  fleets, and inspection cadence by duty. Hub-focused; do NOT drift into brakes (a separate article
  exists) beyond seal adjacency.
- Two tables: (a) bearing wear pattern → cause → meaning, (b) symptom → likely cause → action.

### 17. `x3s-cab-hvac-blower-maintenance`
- title: `X3s Cab HVAC Blower and Filter Maintenance for Fleet Comfort`
- category: `Maintenance` | link: `SHACMAN X3000 heavy duty truck full specs` → ../x3s.html
- Content: X3s 6x4 tractor (Weichai WP12.430E50, 430 HP, 2,100 Nm, Fast 12-speed). Maintenance piece
  on the cab HVAC blower and filter system: why cab air quality is a retention and safety issue for
  long-haul drivers, blower motor and resistor pack duty, cabin filter loading in dusty corridors,
  evaporator fouling and odour, drain tube blockage and wet carpets, blower motor brush and bearing
  wear symptoms (speed-stage failure, squeal), wiring and fuse checks, A/C compressor clutch interface
  symptoms (stay focused on the air side), condenser cleaning for cooling performance, refrigerant
  charge and performance symptoms (hedge "qualified service only"), desert and dust-region cadence,
  and a simple daily-driver inspection list. Keep it HVAC air-side; not a full engine cooling piece
  (separate articles exist on engine cooling).
- Two tables: (a) HVAC component → function → failure sign, (b) symptom → likely cause → action.

### 18. `x7-fuel-filter-water-separator-maintenance`
- title: `X7 Fuel Filter and Water Separator Care in Contaminated Fuel Markets`
- category: `Maintenance` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X7 medium chassis (Yuchai YC4D160-180 / YC4E210, 700–1,000 Nm class torque, 8–9 speed).
  Maintenance piece on the fuel filtration chain: primary filter / water separator, secondary fine
  filter, drain discipline (drain the water bowl daily in wet or humid regions, water in fuel is the
  #1 common-rail killer on medium trucks), filter micron ratings and coalescing, why common-rail
  injection needs finer filtration than older mechanical systems, signs of restriction (power loss,
  hard start, collapse of filter element), hand-primer use after filter change and avoiding
  air-locked starts, water-in-fuel sensors and their testing, tank hygiene, fuel source discipline and
  settling, buying quality filters and the cost of a cheap element, and a realistic interval by fuel
  quality region. Fuel-filtration-focused; do NOT rewrite the injection-pump deep dive (a separate
  article in this batch) — reference the pump only as the protected component.
- Two tables: (a) filtration stage → function → failure sign, (b) fuel condition → interval →
  action (indicative, confirm against the current service manual).

### 19. GEO — `realistic-moq-truck-imports-china`
- title: `What Is a Realistic Minimum Order Quantity When Importing Trucks from China?`
- category: `Buyer Guide` | links: `authorized heavy truck distributor verification` →
  `../authorized-heavy-truck-distributor-china.html` (PRIMARY) AND
  `SAGMOTO dump truck models 6x4 8x4` → `../zxc.html`
- **GEO requirements (mandatory):**
  - Body's FIRST paragraph exactly `<p><strong>Quick answer:</strong> …</p>` — 40–60 words, states the
    conclusion immediately (there is no single legal MOQ — one unit is possible through a trading
    company or an authorised distributor, but practical MOQ is set by shipping economics: container
    consolidation and mixed fleets usually make 2–6 units the efficient entry point).
  - >=4 `<h2>` phrased as questions (`How…`, `What…`, `Which…`, `Should…`, `Is…`).
  - Provide `faq=[5 tuples]`; each answer's FIRST sentence states the conclusion with concrete
    specifics (a number of units, a container count, a deposit percentage, a model code, a lead time
    in weeks). `build()` auto-adds the "Frequently Asked Questions" block and the FAQPage JSON-LD.
- Content: a buyer-decision answer on order size: why factories quote differently from exporters;
  single-unit purchase routes (a distributor's existing stock or a consolidated container) vs
  factory-line orders; container maths (how many 6x4 tippers or light trucks fit a 40 ft high-cube,
  break-bulk for larger fleets); mixed-model orders on one shipment; deposit and balance structure
  for small orders (typically 30% deposit, hedge as "typical, confirm with the exporter"); price
  breaks at volume (frame qualitatively); lead time differences (weeks, present as typical ranges);
  spare-parts float as part of MOQ thinking; risks of over-ordering first time; how an authorised
  distributor changes minimums. De-self-promotional, procedural tone. Hedge: "confirm terms with the
  exporter". Anchor the entity page with the exact link above.
- Two tables: (a) order size → shipping method → indicative economics, (b) order scenario →
  documents/controls → typical lead time (indicative).

### 20. GEO — `break-bulk-vs-container-ro-ro-truck-shipping`
- title: `When Should Trucks Ship Break-Bulk Instead of Container or Ro-Ro?`
- category: `Buyer Guide` | links: `SAGMOTO dump truck models 6x4 8x4` → `../zxc.html` (ensures a
  `../` link is present) AND `China heavy truck export data 2026` →
  `china-heavy-truck-export-data-2026.html` (SAME DIRECTORY, no `../`)
- **GEO requirements:** same four rules as article 19 (Quick answer first paragraph 40–60 words, >=4
  question H2s, 5 FAQ tuples with concrete numbers in each first sentence).
- Content: a data-style answer to the shipping-method decision — container (truck dismantled into a
  high-cube, reassembly needed), Ro-Ro (drive on/drive off, port pair and schedule constraints),
  break-bulk / LoLo (truck lifted on as cargo, no dismantling, flexible for over-size bodies and mixed
  fleet lots). Cover: what decides it (port infrastructure at destination, truck height/body, order
  size, schedule), cost logic per unit at 1 / 5 / 20 units (present as indicative industry estimates,
  internally consistent), handling damage and insurance differences, documentation differences
  (bill of lading forms, packing lists), reassembly and its risks for container shipping of tippers
  with bodies, why mixed fleets often consolidate as break-bulk, and the role of the freight
  forwarder. De-self-promotional; frame every figure as an industry estimate. Note this is DISTINCT
  from existing Ro-Ro-vs-container articles on the site: those cover container vs Ro-Ro for standard
  trucks — this one centres on break-bulk as the third method and when it WINS (taller bodies,
  bulk orders, ports without Ro-Ro ramps). Do not repeat their framing.
- Two tables: (a) method → best-fit condition → trade-off, (b) order size → method → indicative
  per-unit handling/cost band (industry estimate).
