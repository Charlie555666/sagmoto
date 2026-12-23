# BRIEF — 2026-12-02 batch (20 articles) for sagmoto-trucks.com/blog

You are writing **5 English B2B articles** for a Chinese heavy-truck exporter's blog (SAGMOTO brand).
Audience: overseas fleet owners, dealers, importers. Tone: technical, specific, commercially useful.
No hype, no "in today's fast-paced world", no "as we wrote before". Push SAGMOTO as the brand throughout.

## Hard rules

1. **Model whitelist — only these 14:** X3s, E3, E3 MAX, X6, X6s, X7, X9, X9s, E9, i9, E1st, Z3, X5, i5.
   **NEVER** write E5, E6, E7, X4, X8, i6, i7, Z5 or any other model code. Comparisons may only be
   whitelisted-model vs whitelisted-model, or vs a *real* competitor (SHACMAN X3000, Dayun, Golden Dragon,
   Isuzu, FAW, HOWO, Scania, Volvo, JAC, Foton, Sitrak, Beiben, Tatra, etc.). A banned model anywhere in
   the file fails the whole batch. "SHACMAN X3000" is a REAL legacy platform (it is the basis of the X3s
   page) and is allowed only as a comparison baseline — never as a SAGMOTO model.
2. **Length: 1700–1880 words** in the `body` string (target ~1780). The generator prints word counts —
   if it prints `WC!`, adjust and regenerate. Body must be >=1500 words after tag-stripping.
3. **Every article needs:** >=2 `<table>` (each with a `<tr><th>` header row), >=2
   `<div class="key-point">…</div>` boxes, 8–12 `<h2>` sections, and 1–2 internal keyword links
   (exact anchor text from the table below) inside ordinary paragraphs.
4. **No CJK characters anywhere. No non-ASCII in slug/title/desc** (use "Sao Tome", not "São Tomé").
   No image placeholders, no "TODO". Hedge market stats with "industry estimates", "typical",
   "in most export markets" — never present an invented figure as an official statistic.
5. **Don't claim certifications or emissions compliance the trucks don't have.** Say "engine options
   that can be calibrated to the emission standard your market requires" instead.
6. **No duplicated sentences across articles** — a site-wide dup-sentence check runs and fails the
   batch. Write each article from scratch; never reuse a boilerplate paragraph. Also avoid reusing
   sentences from earlier batches (the checker compares against all 1298 existing articles).
7. `desc` must be **148–158 chars**, unique, with no double quotes inside. `title` 55–78 chars.
   Every title must contain a concrete model code or a market name (GEO question titles excepted).
8. Article HTML goes inside the Python `body` string: `<p>`, `<h2>`, `<h3>`, `<ul><li>`, `<table>`.
   All figures in tables must be plausible and internally consistent.

## How to produce the files

Copy this skeleton into `_build/gen_20261202_pN.py` (N = your part number), then run
`C:/Users/69498/.workbuddy/binaries/python/versions/3.13.12/python.exe _build/gen_20261202_pN.py`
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

`bloggen_lib.py` already has DATE=2026-12-02. For the 2 GEO articles (PART 4 only), also pass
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

Example: `<p>Fleets needing a longer haul envelope can review the <a href="../qyc.html">SAGMOTO tractor trucks prime mover</a> range before fixing the axle ratio.</p>`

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

# PART 1 (gen_20261202_p1.py) — 5 Market Analysis, brand-new countries

### 1. `e9-nauru-market`
- title: `SAGMOTO E9 in Nauru: Light Trucks for Phosphate and Island Supply`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Nauru — a single raised coral island, roughly 21 square kilometres, with one ring road and no
  rail network; nearly all fuel, food and building material arrives by sea; legacy phosphate mining on the
  central plateau and rehabilitation work; a small fleet base with short, repetitive delivery loops.
  E9 4x2 light truck (YC4FA115-130 / YC4D130-160 HP, 400–600 Nm, 6-speed, front disc brakes, 4x2) for
  municipal supply, water, aggregate and port-to-site shuttle. Cover: salt-air corrosion, tropical heat,
  short gearing, brake duty on the short descent from the plateau, why front disc brakes help on stop-start
  island loops, air filtration for coral dust, fuel quality and filtration, tiny dealer base and long sea
  lead time for parts, landed cost and shipping consolidation, parts float. Hedge: "confirm shipping
  schedule and port handling capacity before fixing a delivery date". Keep it a market-condition piece,
  NOT a purchase checklist.
- Two tables: (a) island duty/condition → E9 spec fit, (b) indicative landed-cost components.

### 2. `x5-tuvalu-market`
- title: `SAGMOTO X5 in Tuvalu: 10-18 t Cargo Trucks for Atoll Logistics`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Tuvalu — nine low coral atolls, very low elevation, Funafuti as the main population and port
  centre, no deep-water berth in most places so cargo is lightered ashore; narrow atoll roads, imported
  aggregate and water, cyclone-season planning, high humidity and salt spray. X5 180–240 HP, 700–1,000 Nm,
  10–18 t GVW, 4x2/6x4 for flatbed, box and tanker bodies. Cover: why a 4x2 is usually enough on flat
  atoll roads, narrow reef-side roads and turning space, ground clearance vs loading ramps, salt-air
  corrosion and underbody sealing, high ambient temperature and cooling, fuel quality, grid/utility supply
  vehicles, sea-lead-time for parts and a parts float, shipping consolidation and landed cost. Hedge all
  weight/road rules as "confirm locally".
- Two tables: (a) body/chassis fit by atoll duty, (b) landed-cost and lead-time components.

### 3. `e3-kiribati-market`
- title: `SAGMOTO E3 in Kiribati: 245-300 HP Trucks for Causeway and Port Haul`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Kiribati — island groups scattered across the equator and a very large exclusive economic zone,
  South Tarawa as the crowded urban and port centre, causeway links between islets, copra and fisheries
  cargo, public works and aggregate movement, sea-level exposure and coastal erosion, salt spray.
  E3 245–300 HP, 960–1,250 Nm, Hande STR-13 axles (13 t single / 26 t tandem), 4x2 or 6x4, 6–8 speed.
  Cover: short high-cycle causeway shuttles, stop-start clutch and brake wear, 6x4 vs 4x2 on soft or
  damaged surfaces, tropical heat and cooling, air filtration for coral dust, corrosion from salt spray,
  fuel quality and filtration, parts lead time by sea and dealer distance, landed cost and duty. Hedge:
  "confirm permitted axle loads and causeway weight limits before ordering".
- Two tables: (a) terrain/duty → chassis fit, (b) indicative operating-cost lines.

### 4. `i9-qatar-market`
- title: `SAGMOTO i9 in Qatar: Electric Tractors for Port and Industrial Drayage`
- category: `Market Analysis` | link: `SAGMOTO new energy electric trucks` → ../new-energy.html
- Content: Qatar — Hamad Port, Mesaieed Industrial City, LNG and petrochemical logistics, high ambient
  heat (often above 40 °C in summer), short predictable port and industrial drayage loops, national
  efficiency and diversification programmes (describe as policy direction, do not assert a specific
  mandate). i9 4x2 electric tractor: 280 kW PMSM, 131 kWh LFP, 2,000 Nm, single-speed. Cover: why short
  predictable mileage fits a 131 kWh pack, depot overnight charging with no public DC network assumed,
  battery thermal management in extreme heat and its parasitic load, regen braking on flat port roads,
  electricity cost vs imported diesel, salt-air corrosion and sealed connectors, grid capacity at the
  depot, duty-cycle modelling and cost per container moved, tyre wear from instant torque. Hedge: "grid
  capacity, tariff and charging standards should be confirmed locally before ordering".
- Two tables: (a) route/energy per day estimate, (b) 5-year energy cost comparison (industry estimate).

### 5. `z3-azerbaijan-market`
- title: `SAGMOTO Z3 in Azerbaijan: 520 HP Tractors for Caspian Corridor Haul`
- category: `Market Analysis` | link: `Z3 tractor truck 520HP Cummins M13` → ../z3.html
- Content: Azerbaijan — Caspian Sea hub, the Middle Corridor / TRACECA transit route linking Central Asia
  to the South Caucasus and onward, Baku-Tbilisi-Kars rail as a parallel intermodal leg, Alat Free Economic
  Zone, Baku port, mountain grades on the western corridors, cold winters and hot summers. Z3 6x4 long-haul
  tractor: Cummins M13 520 HP, 2,460 Nm, Eaton 12-speed AMT, hydraulic retarder option. Cover: why 520 HP
  and 2,460 Nm suit long grades at high combination weight, AMT calibration for mixed mountain/highway
  duty, hydraulic retarder value on long descents and brake wear, cab and bunk for multi-day transit,
  cold-start at winter temperatures and cooling at summer temperatures, fuel quality and filtration,
  cross-border documentation and TIR-style transit (describe generally, do not assert a certification),
  service network and parts lead time along a corridor, resale and total cost. Hedge: "confirm current
  transit rules, axle load limits and the emission calibration your market requires".
- Two tables: (a) corridor duty → Z3 attribute, (b) indicative 5-year ownership cost lines.

---

# PART 2 (gen_20261202_p2.py) — 3 Deep Dive + 2 Comparison

### 6. `x9s-wastegate-boost-control-deep-dive`
- title: `X9s Wastegate and Boost Control: Managing a 400-540 HP Weichai`
- category: `Product Deep Dive` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: X9s 6x4 construction/port/mining chassis (Weichai WP10H, 400–540 HP, 1,900–2,500 Nm).
  Component physics deep dive on turbocharger boost control: what a wastegate does (bypasses exhaust
  around the turbine to cap boost and shaft speed), spring/actuator types, pneumatic vs electronic
  control, the ECU closed loop on manifold pressure, boost threshold vs low-rpm torque on a loaded
  tipper climbing a quarry ramp, compressor surge and overboost protection, altitude and high-ambient
  derate, interaction with EGR and charge-air cooling, exhaust back pressure, air-filter restriction as a
  hidden cause of low boost, symptoms (black smoke, lazy spool, limp mode, whistle), diagnosis with a
  boost gauge and actuator travel check, and why "more boost" is not a tuning goal on a work truck.
  Keep it physics-and-selection, not a generic service checklist. Do NOT write a separate charge-air
  cooler article (another article in this batch covers oil/charge-air cooling on the X6s) — mention
  charge-air only in passing here.
- Two tables: (a) boost-control component → function → failure sign, (b) symptom → likely cause → check.

### 7. `e3-max-cylinder-head-gasket-deep-dive`
- title: `E3 MAX Cylinder Head and Gasket: Sealing a 520 HP Weichai WP12`
- category: `Product Deep Dive` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: E3 MAX 6x4 tractor (Weichai WP12.460–520, ISZ540 option, 2,300–2,400 Nm, Fast 12JSD200T).
  Deep dive on the cylinder head and head gasket as a sealing system: combustion pressure and temperature
  the joint must contain, multi-layer steel (MLS) gasket construction and coating, fire ring, coolant and
  oil passage sealing, head bolt torque-to-yield and clamping load distribution, head flatness and surface
  finish limits, liner protrusion and its effect on the seal, thermal cycling and differential expansion
  between cast iron head and block, overheating as the root cause (coolant loss, radiator, fan drive,
  water pump), cavitation and coolant chemistry, symptoms (coolant in oil, oil in coolant, white exhaust,
  pressure in the expansion tank, misfire on cold start), diagnosis (compression test, cylinder leak-down,
  block test for combustion gas in coolant), and why a correct re-torque/surface-prep procedure decides
  whether a replacement lasts. Physics-and-failure analysis, not a step-by-step repair manual.
- Two tables: (a) sealing failure mode → mechanism → diagnostic sign, (b) head/joint inspection parameter
  → typical tolerance (state as "typical, confirm against the current service manual").

### 8. `x6s-oil-cooler-deep-dive`
- title: `X6s Oil Cooler and Charge-Air Cooling: Thermal Control on a 480 HP Tipper`
- category: `Product Deep Dive` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: X6s 6x4 tipper (Weichai WP12.480, 480 HP, 2,200 Nm, Fast 12JS160TA / AMT, ~45 t GVW).
  Deep dive on thermal management: engine oil cooler (plate or shell-and-tube, coolant-to-oil), the oil
  temperature window where viscosity still protects the bearings, why low-speed high-load tipper work on a
  quarry ramp generates heat without much ram-air flow, thermostat/bypass behaviour, charge-air cooler
  (intercooler) and intake air density, the relationship between intake temperature, smoke and torque,
  radiator/fan/charge-air cooler stack ordering and air-side restriction, coolant formulation and cavitation,
  fouling from dust and oil mist, symptoms (oil temperature creep, rising intake temperature, derate,
  coolant-oil mixing, external weep), diagnosis with temperature differentials across the cooler, and
  cleaning vs replacement. Keep it a component-and-physics piece; do not drift into a full cooling-system
  service manual (a radiator maintenance article already exists on the site).
- Two tables: (a) thermal component → function → failure sign, (b) duty condition → heat load → mitigation.

### 9. `x9-vs-shacman-x3000-comparison`
- title: `SAGMOTO X9 vs SHACMAN X3000: Two 6x4 Heavy Tractors Compared`
- category: `Comparison Guide` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: fair, factual platform-generation comparison — X9 (Weichai WP13 550 HP, 2,550 Nm, 12-speed /
  AMT, ~49 t combination) vs the SHACMAN X3000 legacy 6x4 platform (Weichai WP12.430E50 430 HP,
  2,100 Nm, Fast 12-speed, 3.7–4.1 final drive — the platform behind the X3s). Frame it as "new-generation
  flagship vs proven legacy platform", NOT as two rival brands. Cover rated power/torque and what 120 extra
  HP does on a long grade, transmission calibration and AMT availability, rear-axle ratio choices and
  their effect on cruise rpm vs gradeability, cab, bunk and NVH, tare, fuel on similar long-haul duty,
  service network and parts commonality, price positioning, resale, and the case for choosing a proven
  lower-cost platform on predictable medium-duty routes. Be explicit that specs vary by market/year and
  must be confirmed against the current spec sheet. Do not disparage the older platform. Include "who
  should buy which" and a decision checklist. Note: "SHACMAN X3000" is a REAL platform and allowed here
  as the comparison baseline only.
- Two tables: (a) spec comparison, (b) 5-year ownership cost lines (industry estimates).

### 10. `x6s-vs-dayun-dump-comparison`
- title: `SAGMOTO X6s vs Dayun: 6x4 Dump Truck Buying Comparison`
- category: `Comparison Guide` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: X6s (Weichai WP12.480, 480 HP, 2,200 Nm, Fast 12JS160TA / 12JZ160 AMT, ~45 t GVW tipper duty)
  vs Dayun (a real Chinese heavy-truck manufacturer; describe its 6x4 dump platform in the common
  350–460 HP Weichai-powered class typical for the segment, without asserting an exact model code).
  Compare powertrain and torque curve, gearbox and PTO for the tipper body, frame section and body volume,
  hub-reduction vs single-reduction axles, gradeability on quarry ramps, cab and tare, payload, fuel on
  short high-cycle duty, parts availability and price band. Be honest that both draw on a broadly similar
  Chinese supply chain; the decision often comes down to dealer support, the body builder and financing.
  Do not disparage; frame by duty cycle. Include "choose X6s if…, choose Dayun if…" and a decision checklist.
- Two tables: (a) spec comparison (hedge competitor figures as "segment-typical, confirm current spec"),
  (b) duty-cycle fit matrix.

---

# PART 3 (gen_20261202_p3.py) — 1 Comparison + 2 Buying + 2 Application

### 11. `i5-vs-golden-dragon-ev-comparison`
- title: `SAGMOTO i5 vs Golden Dragon EV: Urban Electric Light Truck Comparison`
- category: `Comparison Guide` | link: `SAGMOTO new energy electric trucks` → ../new-energy.html
- Content: i5 (160 kW PMSM, 100 kWh LFP, 1,050 Nm, single-speed, 7.5–12 t GVW urban electric) vs Golden
  Dragon (a real Chinese bus/light-truck manufacturer with battery-electric light logistics vehicles;
  describe a segment-typical 80–120 kWh LFP, ~120–160 kW urban electric light truck without asserting an
  exact model code). Compare battery capacity and chemistry, usable vs nominal energy, motor power/torque
  and single-speed reduction, range on a stop-start urban loop, AC depot charging vs DC fast charging,
  payload and tare, body flexibility (box, flatbed, reefer), battery thermal management in hot climates,
  regenerative braking, battery warranty terms and state-of-health reporting, telematics, service network,
  price band and residual value. Note where a 100 kWh pack is sufficient and where a larger pack earns its
  cost. Do not disparage; include a decision checklist and "choose i5 if…, choose the alternative if…".
- Two tables: (a) three-electric spec comparison, (b) urban duty-cycle fit matrix.

### 12. `x7-sao-tome-import-checklist`
- title: `Importing an X7 to Sao Tome: Medium Truck Purchase Checklist`
- category: `Buying Guide` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Sao Tome and Principe — a small two-island Gulf of Guinea state, cocoa and coffee agriculture,
  steep volcanic terrain on the main island, tropical rainforest humidity, narrow roads, everything by sea,
  limited port handling. Buying/import checklist for the X7 4x2 medium chassis (Yuchai YC4D160-180 /
  YC4E210, 700–1,300 Nm, 8–9 speed) for produce collection, municipal supply and light construction.
  Step-by-step: define duty and body; confirm axle load and road rules locally; specification annex
  (engine, gearbox, axle ratio, body, brake spec, tropical cooling and sealed electrics); proforma invoice,
  commercial invoice, packing list, bill of lading, certificate of origin, any required pre-shipment
  inspection; shipping method and port handling capacity; insurance; import duty and taxes; pre-delivery
  inspection on arrival; parts float sized for a long sea lead time; warranty at a distance; driver and
  mechanic training. DISTINCT from the Nauru/Tuvalu/Kiribati market pieces — this is a purchase/import
  checklist, not market analysis. Hedge all rules as "confirm locally".
- Two tables: (a) landed-cost build-up template, (b) import step → document → indicative timing.

### 13. `e1st-armenia-spec-guide`
- title: `Specifying an E1st for Armenia: 560 HP Tractor Import and Spec Guide`
- category: `Buying Guide` | link: `E1st flagship tractor truck 560HP` → ../e1st.html
- Content: Armenia — landlocked South Caucasus, mountainous terrain, long grades and high passes, cold
  winters and hot summers, transit via Georgian Black Sea ports (Poti / Batumi) or overland routes,
  regional trade corridors. E1st 6x4 flagship tractor (560 HP, 2,600 Nm, 12-speed AMT). Spec + import
  guide: choosing final drive and gearbox for steep loaded grades, engine braking / retarder and brake
  capacity on long descents, cooling for hot summers and cold-start package for winter, altitude effect on
  turbocharged engines, cab and bunk for multi-day transit, tyre and suspension spec for mixed pavement,
  confirm axle-load and dimension limits locally, emission calibration to the market's required standard
  (do not assert a certification), documents and border transit, pre-shipment inspection, parts float for
  a sea-plus-road lead time, warranty at a distance, driver training on mountain descents. Step-by-step,
  DISTINCT from the Azerbaijan market piece (this is a specification/import checklist).
- Two tables: (a) mountain-duty spec checklist, (b) import step → document → indicative timing.

### 14. `x7-ground-power-unit-application`
- title: `X7 Ground Power Unit Trucks: Chassis Spec for Airport GPU Service`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X7 4x2 medium chassis (160–210 HP, 700–1,300 Nm, 8–9 speed) as the base for a mobile airport
  ground power unit (GPU) — a generator set, 400 Hz / 115 V output or 28 V DC as appropriate, cable reels
  and booms, acoustic enclosure, and either PTO-driven or independent genset drive. Cover: why a medium
  4x2 with a low frame and good manoeuvrability suits apron work, axle-load budget with a heavy genset
  and fuel, PTO and continuous power demand vs engine idle, cooling and ventilation for an enclosed
  generator in hot weather, acoustic treatment, apron speed limits and turning circle, grounding/bonding
  and electrical safety, FOD (foreign object debris) awareness, cable management, daily inspection and
  service cadence, body-builder interface and frame reinforcement. Explicitly distinguish a GPU (electrical
  power supply) from an aircraft refueller (fuel) — they are different vehicles with different approvals.
  Hedge: "confirm the airport authority's equipment standards and any approvals it requires" — do not
  assert a certification. Application piece, factual.
- Two tables: (a) GPU system → chassis requirement, (b) duty cycle and service cadence.

### 15. `x9s-underground-mining-application`
- title: `X9s Underground Mining Trucks: 6x4 Haulage Spec for Tunnel Work`
- category: `Industry Application` | link: `SAGMOTO off-road 4x4 mining trucks` → ../off-road-4x4.html
- Content: X9s 6x4 (400–540 HP, 1,900–2,500 Nm) in LARGE-SECTION underground / ramp haulage — decline
  tunnels and cavern projects where a road-going 6x4 tipper can physically operate, as distinct from
  low-seam underground mining that requires dedicated low-profile LHD equipment. Be explicit about that
  boundary: state that narrow headings demand purpose-built underground trucks and that a 6x4 chassis is
  for wide ramps and portal-to-face haulage only. Cover: gradient and sustained low-speed torque, cooling
  in a confined high-ambient environment, engine emissions and the ventilation burden (describe as a
  ventilation planning issue; do not assert any emissions certification), exhaust aftertreatment and
  particulate control as a spec question, lighting and visibility, reversing alarms and cameras, braking
  and retarder on long declines, tyre protection and cut resistance, air filtration for high dust load,
  frame and body reinforcement for rock, load securement, cycle time and cost per tonne, driver safety and
  traffic management in a shared ramp. Application piece, not a generic tipper article.
- Two tables: (a) ramp condition → chassis requirement, (b) cycle-time and cost-per-tonne model (estimate).

---

# PART 4 (gen_20261202_p4.py) — 1 Application + 2 Maintenance + 2 GEO

### 16. `e3-septic-sludge-tanker-application`
- title: `E3 Septic and Sludge Tanker Trucks: Municipal Vacuum Chassis Spec`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: E3 (245–300 HP, 960–1,250 Nm, Hande STR-13 axles, 4x2 or 6x4, 6–8 speed) as a vacuum tanker
  for faecal sludge / septic tank emptying and municipal sanitation — a distinct job from high-pressure
  sewer jetting: the task is collection and transport of settled sludge, not pipe cleaning. Cover: tank
  volume vs axle-load budget and the density of sludge (heavier than water — do not quote an exact legal
  limit, hedge as "confirm permitted axle loads locally"), the shifting-liquid load and the need for
  internal baffles, vacuum pump drive via PTO and its duty cycle, hose reels and valving, tank material
  and corrosion resistance, odour and gas safety (hydrogen sulfide, confined-space and ventilation
  awareness — describe as safety practice, not a certification), chassis corrosion from wash-down and
  chemicals, low-speed urban duty and frequent stops, 4x2 vs 6x4 when roads are soft or damaged, body-builder
  interface and frame mounting, daily wash-down and inspection cadence, cost per collection round. Keep it
  an application/spec piece; explicitly note it is NOT a sewer-jetting/cleaning vehicle.
- Two tables: (a) tanker system → chassis requirement, (b) duty cycle and service cadence.

### 17. `x6-center-bearing-maintenance`
- title: `X6 Center Bearing and Driveshaft Maintenance for 6x4 Cargo Trucks`
- category: `Maintenance` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X6 6x4 (Cummins ISM11E5 440 HP, 2,100 Nm) two-piece driveline — the centre (carrier) bearing
  that supports the intermediate shaft, its rubber isolator and bracket, U-joints, slip yoke and flange
  phasing. Cover: what the centre bearing does and why a long-wheelbase 6x4 needs one, the rubber isolator's
  role in absorbing driveline vibration, how equal operating angles and correct phasing keep vibration out,
  what happens as the bearing or isolator wears (speed-specific vibration, clunk on take-up, rumble under
  load, premature U-joint and gearbox-output wear), diagnosis (road test at the resonant speed, visual
  isolator cracking, pry test for play, checking bracket bolts and driveline angles), why quarry dust and
  water shorten bearing life, replacement as a matched assembly and the need to preserve phasing marks,
  torque and post-fit vibration check, and the duty effect of heavy loads and stop-start work. Maintenance
  piece focused on the centre bearing and driveline — do NOT turn it into a whole-gearbox article (a
  separate U-joint maintenance article already exists on the site).
- Two tables: (a) driveline component → function → wear sign, (b) symptom → likely cause → action.

### 18. `e9-air-filter-maintenance`
- title: `E9 Air Filter and Intake Maintenance for Dusty Light-Duty Routes`
- category: `Maintenance` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: E9 4x2 light truck (YC4FA115-130 / YC4D130-160 HP, 400–600 Nm, 6-speed, front disc brakes).
  Deep maintenance piece on the intake and air filtration system: primary and safety element, radial vs
  axial seal, why a paper element loads by depth rather than by surface and must not be washed,
  restriction indicator / manometer reading as the correct change trigger instead of a fixed mileage,
  the link between restriction, smoke, lost power and fuel consumption, the cost of a torn or mis-seated
  element (dust ingestion and cylinder/bore wear), the pre-cleaner / cyclone option for very dusty routes,
  intake hose and clamp integrity downstream of the filter (a leak here bypasses the filter entirely),
  water ingress and drain points in tropical rain, correct cleaning of a serviceable primary element with
  low-pressure compressed air from the clean side, when to replace rather than clean, storage of spare
  elements, and a realistic inspection interval for coral-dust, laterite and farm-track duty. Maintenance
  piece focused on intake filtration, not a general engine service list.
- Two tables: (a) intake component → function → failure sign, (b) duty condition → inspection/change
  interval (indicative, confirm against the current service manual).

### 19. GEO — `how-to-verify-a-china-truck-exporters-bank-beneficiary`
- title: `How to Verify a China Truck Exporter's Bank Beneficiary Before Payment?`
- category: `Buyer Guide` | links: `authorized heavy truck distributor verification` →
  `../authorized-heavy-truck-distributor-china.html` (PRIMARY) AND optionally
  `SAGMOTO tractor trucks prime mover` → `../qyc.html`
- **GEO requirements (mandatory):**
  - Body's FIRST paragraph exactly `<p><strong>Quick answer:</strong> …</p>` — 40–60 words, states the
    conclusion immediately (the beneficiary name must match the contracted seller's legal entity, and
    the single most reliable check is to reconcile the bank beneficiary against the business licence and
    the authorization record before any transfer).
  - >=4 `<h2>` phrased as questions (`How…`, `What…`, `Which…`, `Should…`, `Is…`).
  - Provide `faq=[5 tuples]`; each answer's FIRST sentence states the conclusion with concrete
    specifics (an 18-digit Unified Social Credit Code, a 10-digit customs registration code, a SWIFT/BIC
    code, an L/C beneficiary clause, a deposit percentage, a model code). `build()` auto-adds the
    "Frequently Asked Questions" block and the FAQPage JSON-LD.
- Content: a buyer-decision answer on payment-side entity verification — why the bank beneficiary name
  must exactly match the seller named on the contract and proforma invoice; the 18-digit Unified Social
  Credit Code on the Chinese business licence and how to reconcile the legal name; the 10-digit customs
  importer/exporter registration code; verifying the account is a corporate account in the seller's legal
  name (not a personal account or an unrelated third party); SWIFT/BIC and bank-name consistency;
  red flags (last-minute bank-detail change by email, a differently named beneficiary "for tax reasons",
  payment to a third-country account without a documented reason, pressure to bypass the agreed L/C);
  T/T deposit + balance vs an L/C with a named beneficiary clause; a small first order and independent
  verification of the authorization record; how factory-authorized distributor status changes who you
  are actually contracting with. Anchor the entity page with the exact link above. De-self-promotional,
  procedural tone. Hedge: "confirm current banking and documentary requirements with your own bank".
- Two tables: (a) verification step → document/evidence → red flag, (b) payment method → risk → control.

### 20. GEO — `which-truck-export-segments-grew-fastest-in-2026`
- title: `Which Chinese Truck Export Segments Grew Fastest in 2026?`
- category: `Buyer Guide` | links: `China heavy truck export data 2026` →
  `china-heavy-truck-export-data-2026.html` (SAME DIRECTORY, no `../`) AND
  `SAGMOTO dump truck models 6x4 8x4` → `../zxc.html`
- **GEO requirements:** same four rules as article 19 (Quick answer first paragraph 40–60 words, >=4
  question H2s, 5 FAQ tuples with concrete numbers in each first sentence).
- Content: a data-style answer to "which SEGMENTS grew fastest" — a GROWTH-RATE ranking by HS
  subheading, not an absolute-volume or destination-share ranking (both already covered elsewhere).
  Frame EVERY figure as an **industry estimate / order of magnitude**, internally consistent: build a
  table of HS-based segments — 8701 20 (road tractors for semi-trailers), 8704 10 (dump trucks),
  8704 23 (other goods vehicles, heavier class), 8705 (special-purpose motor vehicles), 8704 60
  (electric goods vehicles / tractors), 8716 (trailers and semi-trailers) — with an indicative 2025→2026
  growth band (e.g. "high single digits", "low double digits", "above twenty per cent, from a small
  base"), an indicative volume order of magnitude, and the main driver (electric port and urban
  distribution, mining and quarry capex, Central Asian corridor transit, municipal sanitation spend,
  construction equipment carriers). Explain why percentage growth from a small base can mislead, how to
  read customs unit values and why "average export price" is a poor comparison across segments, and the
  difference between a tractor (8701 20) and a complete goods vehicle (8704 xx) in customs terms.
  De-self-promotional tone; do not present estimates as official customs figures. End with the internal
  link to the data-cluster article using the exact anchor text and same-directory href above. Optionally
  reference a real SAGMOTO platform (e.g. the X6s 6x4 tipper or the i9 electric tractor) only as a
  concrete example of a segment, not as a sales pitch.
- Two tables: (a) HS segment → indicative growth band → volume order of magnitude → main driver,
  (b) segment → representative SAGMOTO platform → parameters a buyer should verify.
