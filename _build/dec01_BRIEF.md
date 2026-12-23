# BRIEF — 2026-12-01 batch (20 articles) for sagmoto-trucks.com/blog

You are writing **5 English B2B articles** for a Chinese heavy-truck exporter's blog (SAGMOTO brand).
Audience: overseas fleet owners, dealers, importers. Tone: technical, specific, commercially useful.
No hype, no "in today's fast-paced world", no "as we wrote before". Push SAGMOTO as the brand throughout.

## Hard rules

1. **Model whitelist — only these 14:** X3s, E3, E3 MAX, X6, X6s, X7, X9, X9s, E9, i9, E1st, Z3, X5, i5.
   **NEVER** write E5, E6, E7, X4, X8, i6, i7, Z5 or any other model code. Comparisons may only be
   whitelisted-model vs whitelisted-model, or vs a *real* competitor (Isuzu Giga, Beiben V3, Tatra
   Phoenix, Sitrak, SHACMAN, FAW, HOWO, Scania, Volvo, JAC, Foton, etc.). A banned model anywhere in
   the file fails the whole batch.
2. **Length: 1650–1950 words** in the `body` string (target ~1780). The generator prints word counts —
   if it prints `WC!`, adjust and regenerate. Body must be >=1500 words after tag-stripping.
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

Copy this skeleton into `_build/gen_20261201_pN.py` (N = your part number), then run
`C:/Users/69498/.workbuddy/binaries/python/versions/3.13.12/python.exe _build/gen_20261201_pN.py`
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

`bloggen_lib.py` already has DATE=2026-12-01. For the 2 GEO articles, also pass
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

# PART 1 (gen_20261201_p1.py) — 5 Market Analysis, brand-new countries

### 1. `x9-greenland-market`
- title: `SAGMOTO X9 in Greenland: 550 HP 6x4 Tractors for Arctic Mine and Port Haul`
- category: `Market Analysis` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: Greenland's freight reality — no road network between settlements, so road haul is
  concentrated around mine sites, hydro projects, airports and the few inhabited fjord corridors;
  extreme cold (−25 to −40 °C), permafrost ground, short summer shipping window; 550 HP / 2,550 Nm
  and why cold-start torque, block heaters, arctic-grade coolant, battery capacity and fuel waxing
  matter; traction on ice and packed snow, tyre strategy, ABS behaviour on low-friction surfaces;
  cab heating and driver welfare on long remote shifts; corrosion from road salt and sea spray;
  parts float sized for a market where a missed shipment means weeks of downtime. Hedge: "confirm the
  permitted axle loads and any site-specific haul-road rules before ordering".
- Two tables: (a) arctic spec checklist, (b) duty/load profile matrix.

### 2. `x6-curacao-market`
- title: `SAGMOTO X6 in Curacao: 440 HP Trucks for Refinery and Port Logistics`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Curacao as a Caribbean refining, bunkering and transshipment hub (Willemstad, Schottegat,
  Bullenbaai terminal); short high-cycle port shuttles, tank-farm movement, construction material and
  container drayage; X6 Cummins ISM11E5 440 HP / 2,100 Nm in 4x2/6x4, payload 9–16.5 t; heat, humidity,
  salt air and corrosion; cooling at ~32 °C ambient; stop-start duty and brake/clutch wear; fuel and
  parts imported by sea so landed cost dominates; dealer distance and parts float. A 4x2 often beats a
  6x4 on tight terminal roads — explain when. Hedge all weight/road rules as "confirm locally".
- Two tables: (a) port-duty spec fit, (b) indicative operating cost lines.

### 3. `e3-saint-lucia-market`
- title: `SAGMOTO E3 in Saint Lucia: 245–300 HP Trucks for Island Construction Supply`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Saint Lucia — steep volcanic terrain, one main north-south corridor (Castries to Vieux Fort),
  tourism construction, aggregate and cement delivery, port at Castries and the Duty Free port;
  E3 245–300 HP, 960–1,250 Nm, Hande STR-13 axles, 4x2 vs 6x4 on narrow switchback roads; short
  gearing and brake duty on long descents; tropical heat, humidity and corrosion; air filtration for
  volcanic dust; small dealer network and parts lead time by sea; landed cost and duty. Keep this a
  market-condition piece, not a purchase checklist.
- Two tables: (a) terrain/duty fit, (b) body/chassis options matrix.

### 4. `x5-palau-market`
- title: `SAGMOTO X5 in Palau: 10–18 t Cargo Trucks for Island Infrastructure`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Palau — small Pacific island group (Koror, Babeldaob), everything by sea, road-building and
  compact-road upgrades, resort and utility supply, water and fuel distribution; X5 180–240 HP,
  700–1,000 Nm, 10–18 t GVW, 4x2/6x4 for flatbed, box and tanker bodies; narrow reef-side roads,
  salt-air corrosion, high humidity, typhoon-season planning; fuel quality and filtration; tiny dealer
  base and long sea lead time for parts; landed cost and shipping consolidation. Hedge: "confirm
  shipping schedule and port handling capacity before fixing a delivery date".
- Two tables: (a) body/chassis fit, (b) landed-cost components.

### 5. `i5-micronesia-market`
- title: `SAGMOTO i5 in Micronesia: Electric Light Trucks for Island Distribution`
- category: `Market Analysis` | link: `SAGMOTO new energy electric trucks` → ../new-energy.html
- Content: Federated States of Micronesia — very short daily delivery loops across small islands, high
  imported-fuel cost, tropical heat; i5 160 kW PMSM, 100 kWh LFP, 1,050 Nm, 7.5–12 t GVW, single-speed;
  why a short predictable daily mileage fits a 100 kWh pack; overnight depot charging, no public DC
  network assumed; electricity cost vs imported diesel; heat and battery thermal management; regen on
  flat island roads; salt-air corrosion; grid capacity at the depot; total cost per delivered case.
  Hedge: "grid capacity and tariff should be confirmed locally before ordering".
- Two tables: (a) route/energy per day, (b) 5-year energy cost comparison (industry estimate).

---

# PART 2 (gen_20261201_p2.py) — 3 Deep Dive + 2 Comparison

### 6. `x9s-brake-drum-friction-deep-dive`
- title: `X9s Brake Drums and Friction: Heat, Wear and Stopping a Loaded 6x4`
- category: `Product Deep Dive` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: X9s 6x4 construction/port/mining chassis (400–540 HP, 1,900–2,500 Nm); how a drum brake
  converts motion to heat, the friction pair (drum + lining), self-energising effect, fade under
  repeated stops, and why a loaded tipper descending a quarry ramp is the worst case; drum vs disc
  trade-off for a work truck; lining compounds and their temperature windows; out-of-round, cracking,
  heat checking, and drum thickness limits; adjustment, bedding-in, and why axle-pair replacement
  matters; air-system pressure and slack adjuster effect on balance; wheel-end heat and bearing
  interaction; inspection interval. Keep it physics-and-selection, not a generic service checklist.
- Two tables: (a) drum vs disc for duty types, (b) symptom → likely cause → action.

### 7. `e3-max-drag-link-deep-dive`
- title: `E3 MAX Drag Link and Steering Linkage: Wear, Play and Road Feel`
- category: `Product Deep Dive` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: E3 MAX 6x4 tractor (Weichai WP12.460–520, 2,300–2,400 Nm) steering system — drag link,
  tie-rod, steering arm, kingpin, and how force flows from steering box to road wheels; what "play"
  in the drag link does to steering precision, tyre wear and driver fatigue; ball-joint vs
  threaded-end designs, seals and grease; symptoms (wander, shimmy, uneven tyre scrub, clunk on
  turn); inspection by rocking the wheel and measuring free play; alignment interaction with toe and
  caster; why a worn drag link mimics a misaligned axle; replacement pairing and torque; road feel on
  a long wheelbase tractor. Component deep dive — do not turn it into a full suspension article.
- Two tables: (a) steering component → function → wear sign, (b) play measurement / limit reference.

### 8. `x6-torque-rod-bushing-deep-dive`
- title: `X6 Torque Rod and Bushing: Keeping a 6x4 Axle in Place Under Load`
- category: `Product Deep Dive` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X6 Cummins ISM11E5 440 HP / 2,100 Nm, 6x4 chassis; what a torque rod (V-rod / reaction rod)
  does — locates the axle, takes driving and braking torque reaction, controls pinion angle; bushing
  materials (rubber vs polyurethane vs spherical joint), compliance vs harshness trade-off; what
  happens when a bushing wears (axle steer, wheel hop, vibration under acceleration, uneven tyre wear,
  driveline angle change); how to inspect (pry bar test, visible cracking, movement under load);
  replacement in axle sets; effect on ride and on prop-shaft life; why heavy haul and stop-start duty
  punish these bushings. Component physics, not a generic maintenance list.
- Two tables: (a) bushing type → duty fit, (b) symptom → likely fault → check.

### 9. `x9-vs-shacman-x6000-comparison`
- title: `SAGMOTO X9 vs SHACMAN X6000: Two 500 HP-Class 6x4 Tractors Compared`
- category: `Comparison Guide` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: fair, factual comparison — X9 (Weichai WP13 550 HP, 2,550 Nm, 12-speed/AMT, ~49 t
  combination) vs SHACMAN X6000 (SHACMAN's flagship 6x4 tractor, Weichai-family power in a broadly
  similar 480–560 HP band, AMT options). Cover rated power/torque, transmission calibration, rear-axle
  ratio choices, cab and bunk, tare, fuel on similar long-haul duty, service network, parts lead time,
  price positioning, resale. Be explicit that spec varies by market/year and must be confirmed against
  the current spec sheet. Do not disparage the competitor; position on duty cycle and support. Include
  "who should buy which" and a decision checklist.
- Two tables: (a) spec comparison, (b) 5-year ownership cost lines.

### 10. `x6s-vs-jac-gallop-dump-comparison`
- title: `SAGMOTO X6s vs JAC Gallop: 6x4 Dump Truck Buying Comparison`
- category: `Comparison Guide` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: X6s (Weichai WP12.480, 480 HP, 2,200 Nm, Fast 12-speed/AMT, ~45 t GVW tipper duty) vs JAC
  Gallop (JAC's heavy 6x4 dump platform, engine options in the ~350–430 HP class typical for the
  segment). Compare powertrain, gearbox and PTO, frame and body volume, hub-reduction vs
  single-reduction axles, gradeability on quarry ramps, cab, tare, payload, fuel on short cycles,
  parts availability and price band. Be honest about similar Chinese supply chains; the decision
  usually comes down to dealer support, body builder and financing. Include "choose X6s if…, choose
  Gallop if…".
- Two tables: (a) spec comparison, (b) duty-cycle fit matrix.

---

# PART 3 (gen_20261201_p3.py) — 1 Comparison + 2 Buying + 2 Application

### 11. `x5-vs-foton-forland-comparison`
- title: `SAGMOTO X5 vs Foton Forland: 10–18 t Medium Cargo Truck Comparison`
- category: `Comparison Guide` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X5 (Cummins/Yuchai 180–240 HP, 700–1,000 Nm, 6–8 speed, 10–18 t GVW, 4x2/6x4) vs Foton
  Forland (Foton's medium-duty cargo platform, engine options in a broadly comparable 150–220 HP
  band). Compare payload, chassis and frame, cab space, body flexibility (flatbed/box/stake), fuel on
  mixed urban-highway duty, service network, parts cost, price positioning, resale. Note where a 4x2
  suffices and where a 6x4 earns its keep. Do not disparage; frame by duty ("city distribution" vs
  "inter-urban building materials"). Include a decision checklist.
- Two tables: (a) spec comparison, (b) duty-fit matrix.

### 12. `e3-burkina-faso-buying-guide`
- title: `Buying an E3 for Burkina Faso: Landlocked Import and Spec Guide`
- category: `Buying Guide` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Burkina Faso is landlocked — cargo arrives via Togo (Lome), Ghana (Tema) or Cote d'Ivoire
  (Abidjan) and moves by road across a border, so transit cost, bond and clearance dominate landed
  price. E3 4x2/6x4 (245–300 HP, 960–1,250 Nm, Hande STR-13 axles) for gold-mine supply, construction
  materials, grain and general cargo; dust and heat, air filtration, cooling; fuel quality and filter
  strategy; documents (proforma, commercial invoice, packing list, bill of lading, certificate of
  origin, transit bond); pre-shipment inspection; parts float sized for a sea-plus-road lead time;
  warranty at a distance; driver training. Step-by-step purchase/import checklist.
- Two tables: (a) landed-cost build-up template, (b) import step → document → timing.

### 13. `e9-bhutan-buying-guide`
- title: `Buying an E9 for Bhutan: Light Truck Import Checklist for Mountain Roads`
- category: `Buying Guide` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Bhutan — steep Himalayan terrain, narrow switchback highways, altitude, monsoon washouts,
  imports via the Indian border (Phuentsholing) with Indian-registration transit; E9 4x2 light truck
  (YC4FA115-130 / YC4D130-160 HP, 400–600 Nm, 6-speed, front disc brakes) for market supply, building
  materials and municipal delivery; short gearing and brake duty on long descents, front-disc
  advantage; altitude effect on naturally aspirated vs turbo engines; dust, monsoon humidity and
  corrosion; documents, border transit, inspection; parts float and warranty at a distance; driver
  training. DISTINCT from the Saint Lucia / Palau market pieces — this is a purchase/import checklist.
- Two tables: (a) mountain-duty spec checklist, (b) import step → document → timing.

### 14. `x9s-cable-drum-application`
- title: `X9s Cable Drum Trucks for Power-Line and Substation Projects`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X9s 6x4 (400–540 HP, 1,900–2,500 Nm) as a cable-drum / transformer transport platform for
  transmission-line and substation construction — flatbed with drum cradles, winch and hydraulic
  loading, or a low bed for transformers; payload and axle-load budget with a heavy drum; load
  securement, drum rotation control and braking on gradients; route survey for narrow access tracks
  and steep site roads; PTO and hydraulic circuit needs; body-builder interface and frame
  reinforcement; cycle time per drum and cost per km; why a 6x4 beats a 4x2 on site access; operator
  safety during unloading. Application piece, not a generic tipper article.
- Two tables: (a) body/equipment → chassis requirement, (b) cycle-time and cost-per-drum model.

### 15. `e3-max-emergency-rescue-application`
- title: `E3 MAX Emergency Rescue Trucks: Spec for Rapid-Response Fleets`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: E3 MAX 6x4 (Weichai WP12.460–520, 2,300–2,400 Nm) as a rapid-response rescue / recovery
  chassis — crane or boom, winch, tool lockers, lighting mast, generator, crew cab conversion; PTO and
  hydraulic demand; chassis reinforcement for crane moment and outrigger loads; axle-load budget with
  equipment and crew; stability on soft ground and outrigger sizing; response-time economics and
  readiness (pre-start checks, fuel, tyre pressure); power for tools (inverter/generator) and why a
  high-torque diesel suits recovery winching; body-builder interface. Note: this is road-based rescue
  logistics, NOT firefighting — a separate fire-tender angle exists elsewhere.
- Two tables: (a) equipment → chassis requirement, (b) readiness and response-cost model.

---

# PART 4 (gen_20261201_p4.py) — 1 Application + 2 Maintenance + 2 GEO

### 16. `x7-aircraft-refuel-application`
- title: `X7 Aircraft Refueler Trucks: Chassis Spec for Aviation Fuel Delivery`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X7 4x2 medium chassis (160–210 HP, 700–1,300 Nm, 8–9 speed) as the base for an aviation
  refueller — tank, pump, meter, filtration/water separator, grounding and bonding, dead-man control,
  bottom-loading; why a medium 4x2 with a low frame and good manoeuvrability suits apron work; axle
  load with a part-full tank; PTO and pump drive; explosion-protection and bonding requirements
  ("confirm the aviation-fuel handling regulations and any approvals your airport authority requires"
  — do not assert a certification); apron speeds and turning circle; filtration and quality control;
  operator training and daily inspection; body-builder interface. Application piece, factual.
- Two tables: (a) refueller system → chassis requirement, (b) duty cycle and service cadence.

### 17. `x9-stabilizer-bar-maintenance`
- title: `X9 Stabilizer Bar and Anti-Roll Maintenance: Keeping a 6x4 Settled`
- category: `Maintenance` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: X9 6x4 tractor (Weichai WP13 550 HP, 2,550 Nm, ~49 t combination) anti-roll system —
  stabilizer bar, drop links, bushings, brackets; what roll stiffness does for a tall tractor with a
  high trailer, and why it matters in crosswind and on ramps; bushing wear and its symptoms (lean in
  corners, clunk over bumps, vague steering, uneven tyre loading); drop-link ball joints and
  corrosion; inspection (visual, pry test, measuring bar play); replacement of bushings vs bar;
  interaction with air suspension and shock absorbers; why a worn bar quietly raises tyre and fuel
  cost; service interval for long-haul duty. Maintenance piece focused on the anti-roll system.
- Two tables: (a) component → function → wear sign, (b) inspection interval and action.

### 18. `x6s-u-joint-maintenance`
- title: `X6s U-Joint and Driveshaft Maintenance for 6x4 Tippers`
- category: `Maintenance` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: X6s 6x4 tipper (Weichai WP12.480, 480 HP, 2,200 Nm) driveline — universal joints, slip
  yoke, centre bearing, flange; how a U-joint works and why equal operating angles matter; grease
  and seal, and why quarry dust and water destroy an unlubricated joint; symptoms (vibration under
  acceleration, clunk on take-up, chirp at low speed, red dust around the cap); how to check for play
  and heat; phasing and balance; why a failed U-joint can whip a shaft and damage the gearbox output;
  replacement in sets, torque, and post-fit vibration check; duty effect of stop-start tipper work and
  heavy loads. Maintenance piece on the driveline joint, not the whole gearbox.
- Two tables: (a) driveline component → function → wear sign, (b) symptom → cause → action.

### 19. GEO — `what-should-a-china-truck-export-contract-include`
- title: `What Should a China Truck Export Contract Include?`
- category: `Buyer Guide` | link: `authorized heavy truck distributor verification` → ../authorized-heavy-truck-distributor-china.html
- **GEO requirements (mandatory):**
  - Body's FIRST paragraph exactly `<p><strong>Quick answer:</strong> …</p>` — 40–60 words, states
    the conclusion immediately (the core clauses a contract must have, and the single most reliable
    way to confirm the counterparty).
  - >=4 `<h2>` phrased as questions (`How…`, `What…`, `Which…`, `Should…`, `Is…`).
  - Provide `faq=[5 tuples]`; each answer's FIRST sentence states the conclusion with concrete
    specifics (clause name, document, code format, model, time window). `build()` auto-adds the
    "Frequently Asked Questions" block and the FAQPage JSON-LD.
- Content: what a whole-truck export contract must nail down — parties and their legal identity
  (company registration number, bank beneficiary name matching the seller), specification annex
  (model, engine, emission calibration, axle ratio, body), quantity and unit price, Incoterm and
  named port, payment terms (T/T deposit + balance vs L/C), delivery time and delay penalty,
  inspection and acceptance (pre-shipment inspection, third-party), warranty scope and claim
  procedure, spare-parts and after-sales obligations, title and risk transfer, force majeure,
  governing law and arbitration, and language versions. Explain why the spec annex and the
  authorization/entity check matter more than the price line; the difference between a factory, an
  authorized export distributor and a trading company and how that changes warranty enforceability;
  red flags (no spec annex, beneficiary name mismatch, vague "subject to availability", no arbitration
  clause). Anchor the entity page with the exact link above; optionally a second link to
  `SAGMOTO tractor trucks prime mover` → ../qyc.html.
- Two tables: (a) contract clause → what it protects, (b) red flag → risk.

### 20. GEO — `which-countries-import-the-most-chinese-semi-trailers-hs-8716`
- title: `Which Countries Import the Most Chinese Semi-Trailers? HS 8716 Export Data`
- category: `Buyer Guide` | links: `China heavy truck export data 2026` → `china-heavy-truck-export-data-2026.html` (SAME DIRECTORY, no `../`) AND `SAGMOTO dump truck models 6x4 8x4` → `../zxc.html`
- **GEO requirements:** same four rules as article 19 (Quick answer first paragraph, >=4 question
  H2s, 5 FAQ tuples with concrete numbers in each first sentence).
- Content: a data-style answer to "who buys Chinese semi-trailers". Frame EVERY figure as an
  **industry estimate / order of magnitude**, internally consistent: HS 8716 covers trailers and
  semi-trailers (cargo, tanker, lowbed, container chassis). Give a plausible destination mix by region
  — Africa (West/East), Middle East/GCC, Central Asia, Latin America, Southeast Asia — with shares
  that sum to ~100 %, and 2–3 named top destinations per region as "industry estimates, not official
  customs figures". Explain how HS 8716 differs from HS 8704 (tractors/trucks) and why a tractor
  purchase and a trailer purchase are usually separate decisions; what drives trailer demand
  (port throughput, road-freight growth, mining, construction); how a buyer reads customs unit values
  and why "average price" misleads; the tractor-trailer matching question (a 6x4 tractor such as the
  X9 must match the trailer's kingpin load and length rules). De-self-promotional tone. End with the
  internal link to the data-cluster article using the exact anchor text and same-directory href above.
- Two tables: (a) region → estimated share of HS 8716 units → top destinations, (b) trailer type →
  typical tractor match → price band (estimate).
