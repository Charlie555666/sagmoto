# BRIEF — 2026-11-30 batch (20 articles) for sagmoto-trucks.com/blog

You are writing **5 English B2B articles** for a Chinese heavy-truck exporter's blog (SAGMOTO brand).
Audience: overseas fleet owners, dealers, importers. Tone: technical, specific, commercially useful.
No hype, no "in today's fast-paced world", no "as we wrote before". Push SAGMOTO as the brand throughout.

## Hard rules

1. **Model whitelist — only these 14:** X3s, E3, E3 MAX, X6, X6s, X7, X9, X9s, E9, i9, E1st, Z3, X5, i5.
   **NEVER** write E5, E6, E7, X4, X8, i6, i7, Z5 or any other model code. Comparisons may only be
   whitelisted-model vs whitelisted-model, or vs a *real* competitor (Isuzu Giga, Beiben V3, Tatra
   Phoenix, Sitrak, SHACMAN, FAW, HOWO, Scania, Volvo, etc.). A banned model anywhere in the file
   fails the whole batch.
2. **Length: 1650–1950 words** in the `body` string (target 1750+). The generator prints word counts —
   if it prints `WC!`, lengthen and regenerate. Body must be >=1500 words after tag-stripping.
3. **Every article needs:** >=2 `<table>` (each with a `<tr><th>` header row), >=2
   `<div class="key-point">…</div>` boxes, 8–12 `<h2>` sections, and 1–2 internal keyword links
   (exact anchor text from the table below) inside ordinary paragraphs.
4. **No CJK characters anywhere.** No image placeholders, no "TODO". Hedge market stats with
   "industry estimates", "typical", "in most export markets" — never present an invented figure as
   an official statistic.
5. **Don't claim certifications or emissions compliance the trucks don't have.** Say "engine options
   that can be calibrated to the emission standard your market requires" instead.
6. **No duplicated sentences across articles** — a site-wide dup-sentence check runs and fails the
   batch. Write each article from scratch; never reuse a boilerplate paragraph.
7. `desc` must be **148–158 chars**, unique, with no double quotes inside. `title` 55–78 chars.
   Every title must contain a concrete model code or a market name (GEO question titles excepted).
8. Article HTML goes inside the Python `body` string: `<p>`, `<h2>`, `<h3>`, `<ul><li>`, `<table>`.

## How to produce the files

Copy this skeleton into `_build/gen_20261130_pN.py` (N = your part number), then run
`C:/Users/69498/.workbuddy/binaries/python/versions/3.13.12/python.exe _build/gen_20261130_pN.py`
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

`bloggen_lib.py` already has DATE=2026-11-30. For the 2 GEO articles, also pass
`faq=[("question","answer"), ... 5 tuples]` — `build()` will append the
`<h2>Frequently Asked Questions</h2>` block AND the FAQPage JSON-LD automatically.

Do **not** touch `blog/index.html`, `sitemap.xml`, or other articles. Do not run git.

## Internal links — use the EXACT anchor text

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

**CRITICAL path rule:** the 9 money pages above (x3s/zxc/qyc/zhc/e1st/z3/new-energy/
off-road-4x4/authorized-heavy-truck-distributor-china) live in the repo ROOT → use `../`.
The one data-cluster article `china-heavy-truck-export-data-2026.html` lives INSIDE blog/ →
same-directory link with NO `../`. Getting this wrong fails the link check.
Never link to `x9s.html` or `e3max.html` — those pages do not exist.

Example: `<p>Fleets needing a longer haul envelope can review the <a href="../qyc.html">SAGMOTO tractor trucks prime mover</a> range before fixing the axle ratio.</p>`

## Spec anchors (keep consistent with the rest of the site)

| Model | Engine / output | Torque | Transmission | Notes |
|---|---|---|---|---|
| X3s | Weichai WP12.430E50, 430 HP | 2,100 Nm | Fast 12-speed | 6x4 tractor, 3.7–4.1 final drive |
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

# PART 1 (gen_20261130_p1.py) — 5 Market Analysis, brand-new countries

### 1. `x9-denmark-market`
- title: `SAGMOTO X9 in Denmark: 550 HP 6x4 Tractors for Nordic Long Haul`
- category: `Market Analysis` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: Danish freight corridors (Great Belt / Fehmarn link, port of Aarhus, Rotterdam–Hamburg
  northbound); flat but windy motorway running, crosswind on bridges and exposed embankments;
  550 HP / 2,550 Nm and why reserve torque matters at 44–48 t with headwind; cab comfort and
  rest-period rules for long Scandinavian legs; winter salt corrosion and underbody washing;
  low-sulphur diesel and AdBlue availability; toll/road-charge and cost-per-tonne-km logic;
  parts float for a market with expensive downtime. Hedge any weight rule as "confirm the permitted
  gross combination weight for your route and axle configuration".
- Two tables: (a) spec/duty matrix, (b) indicative operating cost lines per 100 km.

### 2. `x6-finland-market`
- title: `SAGMOTO X6 in Finland: 4x4 and 6x4 Trucks for Forestry and Winter Roads`
- category: `Market Analysis` | link: `SAGMOTO off-road 4x4 mining trucks` → ../off-road-4x4.html
- Content: Finnish forestry roundwood hauls on gravel forest roads; 4x4 vs 6x4 choice (payload
  9–16.5 t), Cummins ISM11E5 440 HP / 2,100 Nm and low-rpm traction; cold-start, block heater,
  coolant and battery capacity at −25 °C; studded tyres, chain use, ABS/EBS on low-friction surfaces;
  steep short forest grades and hub-reduction or 4x4 engagement; salt and corrosion; long daylight
  in summer vs polar darkness and lighting; dealer distance and parts float. NOTE: an existing
  `x7-timber-forestry-application` article exists — do NOT duplicate its structure or angle;
  this is a Finland market-entry piece, not a body-design piece.
- Two tables: (a) cold-climate spec checklist, (b) 4x4 vs 6x4 duty-fit matrix.

### 3. `e1st-sweden-market`
- title: `SAGMOTO E1st in Sweden: 560 HP Tractors for Timber and Ore Haul`
- category: `Market Analysis` | link: `E1st flagship tractor truck 560HP` → ../e1st.html
- Content: Swedish heavy transport — timber from Norrland, iron ore and mining supply in the north;
  long grades, high gross weights, 560 HP / 2,600 Nm and 12-speed AMT shift logic on loaded climbs;
  hydraulic retarder / engine-brake on long descents with a full load; winter roads, snow, ice and
  tyre strategy; cab insulation and driver comfort for long shifts; fuel and AdBlue supply on remote
  routes; service intervals and uptime economics; resale and parts commonality. Be factual, do not
  assert compliance with any specific national weight class — say "confirm the permitted gross
  combination weight for your route".
- Two tables: (a) spec/gradeability matrix, (b) uptime and service-interval plan.

### 4. `i5-grenada-market`
- title: `SAGMOTO i5 in Grenada: Electric Light Trucks for Island Distribution`
- category: `Market Analysis` | link: `SAGMOTO new energy electric trucks` → ../new-energy.html
- Content: Grenada as a small island market — short, predictable delivery loops (St George's,
  port to hotel/resort supply, supermarket restocking); i5 100 kWh LFP / 160 kW / 1,050 Nm,
  7.5–12 t GVW, single-speed; why short daily mileage fits limited battery capacity; charging
  window maths (overnight depot charging, no public DC network assumed); electricity cost vs diesel
  on an island where fuel is imported; heat, humidity and battery thermal management; steep island
  roads and regenerative braking; salt-air corrosion; grid capacity at the depot; total cost per
  delivered case. Hedge: "grid capacity and tariff should be confirmed locally before ordering".
- Two tables: (a) duty cycle / energy per route, (b) 5-year energy cost comparison (industry estimate).

### 5. `x5-comoros-market`
- title: `SAGMOTO X5 in the Comoros: 10–18 t Cargo Trucks for Island Supply`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Comoros (Moroni, Anjouan, Mohéli) — everything arrives by sea, so landed cost, port
  handling and inter-island feeder logistics dominate; X5 180–240 HP, 700–1,000 Nm, 4x2/6x4,
  10–18 t GVW for general cargo, building materials and water tankers; narrow roads, steep volcanic
  terrain and short gearing; tropical heat, humidity, salt air and corrosion protection; air
  filtration for dust; fuel quality and filter strategy; small dealer network and parts float sized
  for sea lead time; driver training and simple maintenance. Keep itabout market conditions, not a
  purchase checklist (a separate buying guide exists for Cabo Verde).
- Two tables: (a) body/chassis fit matrix, (b) indicative landed-cost components.

---

# PART 2 (gen_20261130_p2.py) — 3 Deep Dive + 2 Comparison

### 6. `i9-bms-battery-management-deep-dive`
- title: `i9 Battery Management System: How a 131 kWh LFP Pack Is Managed`
- category: `Product Deep Dive` | link: `SAGMOTO new energy electric trucks` → ../new-energy.html
- Content: what a BMS actually does — cell voltage monitoring, state of charge / state of health
  estimation, balancing (passive vs active), contactor and pre-charge control, isolation monitoring,
  high-voltage interlock; 131 kWh LFP pack at ~280 kW PMSM / 2,000 Nm, single-speed drivetrain;
  thermal management in hot climates, derating curves, charging C-rate and DC charging window;
  CAN messaging between BMS, motor controller and DCDC; fault codes and limp-home behaviour;
  what a fleet buyer should ask about cell cycle life, warranty and data access.
- Two tables: (a) BMS function → sensor → action, (b) thermal/charging operating envelope.

### 7. `e3-max-high-pressure-pump-deep-dive`
- title: `E3 MAX High-Pressure Fuel Pump: Common Rail Pressure and Timing`
- category: `Product Deep Dive` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: E3 MAX Weichai WP12.460–520 (2,300–2,400 Nm) fuel system; high-pressure pump, rail,
  pressure regulator/metering unit, injector lines; rail pressure ramp at idle vs full load and how
  the ECU closes the loop; injection timing, pilot/main/post injection and combustion noise;
  filtration and water separation, fuel quality sensitivity in export markets; symptoms of a tired
  pump (hard hot start, rail pressure deviation, metal in fuel, black smoke); diagnostic data
  (desired vs actual rail pressure at cranking, idle, full load); why a pump replacement costs more
  than a filter change; do NOT duplicate the existing injector-nozzle maintenance article.
- Two tables: (a) rail-pressure reference points by operating state, (b) symptom → cause → action.

### 8. `x9s-shock-absorber-damper-deep-dive`
- title: `X9s Shock Absorbers and Dampers: Tuning a 6x4 for Mixed Duty`
- category: `Product Deep Dive` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: X9s 6x4 construction/port/mining chassis (400–540 HP, 1,900–2,500 Nm); what a damper
  controls vs what the leaf spring controls (sprung vs unsprung mass, oscillation decay);
  compression/rebound valving, twin-tube vs monotube, gas charge and fade under corrugations;
  cab dampers vs axle dampers; how mixed duty (loaded quarry loop then empty motorway) demands a
  compromise; matching damper spec to spring rate and tyre; failure signs (cupped tyres, nose dive,
  cab hop, oil mist, worn bushings); inspection interval and replacement in pairs. Note this is a
  component deep dive — the site already has separate suspension-maintenance articles, so keep the
  angle on damper physics and selection, not on a service checklist.
- Two tables: (a) damper type → duty fit, (b) symptom → likely damper fault.

### 9. `x9-vs-isuzu-giga-tractor-comparison`
- title: `SAGMOTO X9 vs Isuzu Giga: Which 550 HP-Class 6x4 Tractor Fits?`
- category: `Comparison Guide` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: fair comparison — X9 (Weichai WP13, 550 HP, 2,550 Nm, 12-speed/AMT, ~49 t combination)
  vs Isuzu Giga (6x4 tractor, 6UZ1/6WG1-class engine family roughly 380–520 HP band, automated
  manual options). Cover rated power/torque, transmission calibration, rear axle ratio choices,
  cab and bunk, tare weight, fuel expectations on similar duty, service network and parts lead
  time, price positioning, resale. Be explicit that spec figures vary by market/year and should be
  confirmed against the current spec sheet. Do not disparage the competitor — position on duty cycle.
  Include a "who should buy which" section and a decision checklist.
- Two tables: (a) spec comparison, (b) 5-year ownership cost lines.

### 10. `x6s-vs-beiben-v3-dump-comparison`
- title: `SAGMOTO X6s vs Beiben V3: 6x4 Dump Truck Buying Comparison`
- category: `Comparison Guide` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: X6s (Weichai WP12.480, 480 HP, 2,200 Nm, Fast 12-speed / AMT, ~45 t GVW tipper duty)
  vs Beiben V3 (North Benz, 6x4 dump, Weichai-family power in the 380–430 HP class typical).
  Compare powertrain, gearbox and PTO, frame and body volume, hub-reduction vs single-reduction
  axles, gradeability on quarry ramps, cab, tare, payload, fuel on short cycles, parts availability
  and price band. Honest about overlapping Chinese supply chains; decision usually comes down to
  dealer support, body builder and financing. Include "choose X6s if…, choose V3 if…".
- Two tables: (a) spec comparison, (b) duty-cycle fit matrix.

---

# PART 3 (gen_20261130_p3.py) — 1 Comparison + 2 Buying + 2 Application

### 11. `x6-vs-tatra-phoenix-offroad-comparison`
- title: `SAGMOTO X6 4x4 vs Tatra Phoenix: Off-Road Chassis Compared`
- category: `Comparison Guide` | link: `SAGMOTO off-road 4x4 mining trucks` → ../off-road-4x4.html
- Content: two genuinely different off-road philosophies — X6 4x4 (Cummins ISM11E5 440 HP /
  2,100 Nm, conventional ladder frame, rigid axles, 9–16.5 t payload) vs Tatra Phoenix
  (backbone tube / swing half-axles, air-cooled or water-cooled Deutz/MAN-family engine options,
  central tyre inflation, legendary articulation). Explain what a backbone chassis does for
  torsional flex and wheel travel, and what a conventional frame does for body mounting simplicity
  and cost. Compare payload, serviceability, parts cost, ride on corrugations, body-builder
  flexibility, price and resale. Do not claim either is universally better; frame by duty
  (quarry haul road vs remote oilfield/military-grade terrain).
- Two tables: (a) architecture/spec comparison, (b) terrain → recommended platform matrix.

### 12. `x3s-antigua-buying-guide`
- title: `Buying an X3s for Antigua: Import Steps, Spec and Parts Plan`
- category: `Buying Guide` | link: `SHACMAN X3000 heavy duty truck full specs` → ../x3s.html
- Content: island buying guide — everything arrives by sea, so freight, port handling, clearance
  and duties dominate landed cost. X3s (WP12.430E50, 430 HP, 2,100 Nm, Fast 12-speed, 6x4 tractor)
  for container haulage from the port, construction material and hotel-supply work; 3.7–4.1 final
  drive choice for short hilly island runs vs flat port shuttle; salt-air corrosion protection,
  cooling at ~30 °C ambient, tropical air filtration; documents (proforma invoice, commercial
  invoice, packing list, bill of lading, certificate of origin); pre-shipment inspection; spare
  parts kit sized for sea lead time; warranty administration at a distance; driver training.
- Two tables: (a) landed-cost build-up template, (b) recommended parts float.

### 13. `e9-cabo-verde-buying-guide`
- title: `Buying an E9 for Cabo Verde: Light Truck Import Checklist`
- category: `Buying Guide` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: E9 4x2 light truck (YC4FA115-130 / YC4D130-160 HP, 400–600 Nm, 6-speed, front disc
  brakes) for inter-island feeder cargo, municipal water delivery and market supply on steep
  volcanic roads; 4x2 limits and why a 6x4 is unnecessary here; short gearing, brake duty on long
  descents, front disc brake advantage; salt air, volcanic dust, air filter and underbody
  protection; consolidation options (one 40 ft HC container vs ro-ro), freight and port handling;
  documents, inspection, parts float, warranty and driver training. DISTINCT from the Comoros market
  piece — this is a step-by-step purchase/import checklist.
- Two tables: (a) specification checklist for island duty, (b) import step → document → timing.

### 14. `x7-pole-erector-utility-application`
- title: `X7 Pole Erector Trucks for Rural Electrification Crews`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X7 4x2 medium chassis (160–210 HP, 700–1,300 Nm, 8–9 speed) as a pole-erector /
  utility body platform — auger, hydraulic crane/boom, pole clamp, outriggers, tool lockers and crew
  bench; PTO and hydraulic circuit requirements; chassis reinforcement and torsion from a digger;
  axle load with poles, tools and crew; stability on soft verges and outrigger sizing; cycle time
  per pole, crew size, route density economics; why a medium 4x2 beats a heavy 6x4 on narrow rural
  tracks; body-builder interface and payload budget; operator safety and daily inspection.
- Two tables: (a) body/equipment → chassis requirement, (b) cycle-time and cost per pole.

### 15. `e9-newspaper-distribution-application`
- title: `E9 for Newspaper and Parcel Distribution: Pre-Dawn Urban Routes`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: time-critical pre-dawn distribution — depot loading windows, fixed routes, tight
  delivery deadlines; E9 4x2 light truck (115–160 HP, 6-speed, front disc brakes) with a box or
  curtain-side body; payload per cubic metre of printed matter vs parcels, deck height and
  side-door layout for kerb-side drops; stop-start clutch and brake duty, why front discs help;
  turning circle on narrow streets, cab ergonomics for frequent in/out; route sequencing and
  cost per drop; cold-start reliability at 04:00; comparison with a larger X5/E3 on the same loop;
  maintenance cadence for high-stop cycles. NOTE: the site has `e9-parcel-courier-application` and
  `e9-last-mile-parcel-route-economics` — do NOT repeat their parcel-economics angle; focus on
  printed-matter distribution, pre-dawn scheduling and mixed newspaper/parcel loads.
- Two tables: (a) body/payload matrix, (b) pre-dawn route timing and cost per drop.

---

# PART 4 (gen_20261130_p4.py) — 1 Application + 2 Maintenance + 2 GEO

### 16. `e3-school-bus-chassis-application`
- title: `E3 Chassis for School Bus Bodies: Seating, Safety and Spec`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: E3 4x2/6x4 chassis (245–300 HP, 960–1,250 Nm, Hande STR-13 axles) as a bus / school-bus
  base — wheelbase choice vs body length and seating count, gross vehicle weight budget once a
  body and 30–50 seats are added; low step height, emergency exits, aisle width, body mounting and
  vibration isolation; braking, ABS/EBS, roll stability and speed limiting; stop-start duty, clutch
  and brake wear on a twice-daily route; driver visibility, mirrors, reversing safety; body-builder
  interface, wiring and homologation documentation ("confirm the passenger-transport regulations
  and any required approvals in your market before ordering" — do NOT assert a certification).
- Two tables: (a) wheelbase → body length → seating capacity, (b) daily duty cycle and service cadence.

### 17. `z3-crankshaft-bearing-maintenance`
- title: `Z3 Crankshaft and Main Bearings: Wear Limits and Overhaul`
- category: `Maintenance` | link: `Z3 tractor truck 520HP Cummins M13` → ../z3.html
- Content: Z3 Cummins M13 (520 HP, 2,460 Nm, Eaton 12-speed AMT) bottom-end — crankshaft journals,
  main and big-end bearings, thrust washers, oil pump and oil gallery; how oil film and clearance
  work, why low oil pressure at hot idle is the warning sign; sources of wear (dirty oil, extended
  drains, fuel dilution, cold-start revving, cavitation, misalignment); measuring journal ovality and
  taper, plastigauge clearance checks, end-float; symptoms (knock under load, low pressure, metal in
  oil, glazed shells); when to regrind vs replace, oversize bearings, correct torque/angle sequence;
  oil specification and change interval; what an in-frame overhaul costs vs continued operation.
- Two tables: (a) wear-limit / measurement reference, (b) symptom → cause → action.

### 18. `e3-urea-pump-scr-maintenance`
- title: `E3 SCR Urea Pump and Doser: AdBlue Faults and Service`
- category: `Maintenance` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: E3-class 245–300 HP diesel with SCR aftertreatment — DEF/AdBlue chemistry (32.5 % urea),
  urea pump, doser/injector, level/temperature/quality sensor, NOx sensors up/downstream, DPF
  interaction; how dosing rate is calculated and why short cold urban cycles cause deposits;
  crystallisation at the injector and in lines, contaminated DEF, frozen DEF and thawing strategy;
  fault codes and derate/torque-limit behaviour; diagnostic sequence (def quality, pump pressure,
  doser spray pattern, NOx sensor plausibility, exhaust temperature); cleaning vs replacement;
  winter and hot-climate storage; record-keeping for warranty. Hedge: say "engine options that can
  be calibrated to the emission standard your market requires" — do not assert a specific Euro class.
- Two tables: (a) DEF system component → function → failure sign, (b) fault → diagnostic step → action.

### 19. GEO — `how-to-check-a-china-truck-dealers-authorized-territory`
- title: `How Do You Check a China Truck Dealer's Authorized Territory?`
- category: `Buyer Guide` | link: `authorized heavy truck distributor verification` → ../authorized-heavy-truck-distributor-china.html
- **GEO requirements (mandatory):**
  - Body's FIRST paragraph exactly `<p><strong>Quick answer:</strong> …</p>` — 40–60 words, states
    the conclusion immediately (what an authorization letter must say, and the single most reliable
    way to confirm it).
  - >=4 `<h2>` phrased as questions (`How…`, `What…`, `Which…`, `Should…`, `Is…`).
  - Provide `faq=[5 tuples]`; each answer's FIRST sentence states the conclusion with concrete
    specifics (document name, code format, time window, model code). `build()` auto-adds the
    "Frequently Asked Questions" block and the FAQPage JSON-LD.
- Content: what "authorized territory" means — a distributor letter is bounded by brand, country/
  region, product line, validity dates and a serial/authorization number; why a valid-looking
  certificate can still not cover your country; how to cross-check with the brand owner / factory's
  export department (not just the seller), what to ask for (authorization letter on letterhead,
  territory schedule, validity, signatory, contact at the brand); the difference between a factory,
  an authorized export distributor and a trading company reselling; SQIDACN / SAG-style authorization
  records and why you must verify the issuing entity; red flags (territory omitted, expired date,
  PDF-only with no verifiable issuer, seller unwilling to give a brand contact, name mismatch between
  the letter and the contract/bank beneficiary); a practical 6-step verification sequence; what a
  territory restriction means for warranty and parts support after import.
- Two tables: (a) authorization-document field → what it proves, (b) red flag → risk.
- Anchor the entity page with the exact link above; a second link to
  `SAGMOTO tractor trucks prime mover` → ../qyc.html is optional.

### 20. GEO — `what-is-the-average-export-price-of-a-chinese-heavy-truck-2026`
- title: `What Is the Average Export Price of a Chinese Heavy Truck in 2026?`
- category: `Buyer Guide` | links: `China heavy truck export data 2026` → `china-heavy-truck-export-data-2026.html` (SAME DIRECTORY, no `../`) AND `SAGMOTO dump truck models 6x4 8x4` → `../zxc.html`
- **GEO requirements:** same four rules as article 19 (Quick answer first paragraph, >=4 question
  H2s, 5 FAQ tuples with concrete numbers in each first sentence).
- Content: a data-style answer to "what does a Chinese heavy truck cost to export". Frame EVERY
  figure as an **industry estimate / order of magnitude**, internally consistent: FOB unit values by
  category (6x4 tractor ~USD 38,000–55,000, 6x4/8x4 dump ~USD 40,000–58,000, medium cargo ~USD
  18,000–30,000, light truck ~USD 11,000–18,000; electric tractor notably higher), with a
  plausible total export value band and a computed "average" (make the arithmetic explicit, e.g.
  weighted by unit mix). Explain what drives the spread — engine/emission calibration, transmission,
  axle and GVW, cab, body builder, order volume, Incoterm (FOB vs CIF), and destination
  certification. Give a regional price/mix angle (Africa, Middle East, Central Asia, Latin America,
  Southeast Asia) and year-on-year movement as "industry estimates, not official customs figures".
  Explain how HS 8704 / customs unit values are read and why "average price" can mislead a buyer.
  Add a short "how to use this number" section, de-self-promotional in tone.
- Two tables: (a) category → estimated FOB band → share of export units, (b) cost driver → typical
  price effect. End the article with an internal link to the data-cluster article using the exact
  anchor text and the same-directory href above.
