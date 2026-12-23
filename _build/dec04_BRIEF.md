# BRIEF — 2026-12-04 batch (20 articles) for sagmoto-trucks.com/blog

You are writing **5 English B2B articles** for a Chinese heavy-truck exporter's blog (SAGMOTO brand).
Audience: overseas fleet owners, dealers, importers. Tone: technical, specific, commercially useful.
No hype, no "in today's fast-paced world", no "as we wrote before". Push SAGMOTO as the brand throughout.

## Hard rules

1. **Model whitelist — only these 14:** X3s, E3, E3 MAX, X6, X6s, X7, X9, X9s, E9, i9, E1st, Z3, X5, i5.
   **NEVER** write E5, E6, E7, X4, X8, i6, i7, Z5 or any other model code. Comparisons may only be
   whitelisted-model vs whitelisted-model, or vs a *real* competitor (Yutong, SHACMAN X3000, FAW,
   HOWO, Scania, Volvo, DAF, MAN, Mercedes, Isuzu, Hino, Foton, Kamaz, Tatra, JAC, etc.). A banned
   model anywhere in the file fails the whole batch. "SHACMAN X3000" is a REAL legacy platform (the
   basis of the X3s page) and is allowed only as a comparison baseline — never as a SAGMOTO model.
2. **Length: 1700–1880 words** in the `body` string (target ~1780). The generator prints word counts —
   if it prints `WC!`, adjust and regenerate. Body must be >=1500 words after tag-stripping.
3. **Every article needs:** >=2 `<table>` (each with a `<tr><th>` header row), >=2
   `<div class="key-point">...</div>` boxes, 8–12 `<h2>` sections, and 1–2 internal keyword links
   (exact anchor text from the table below) inside ordinary paragraphs.
4. **No CJK characters anywhere. No non-ASCII in slug/title/desc** (use straight ASCII apostrophes and
   hyphens only). No image placeholders, no "TODO". Hedge market stats with "industry estimates",
   "typical", "in most export markets" — never present an invented figure as an official statistic.
5. **Don't claim certifications or emissions compliance the trucks don't have.** Say "engine options
   that can be calibrated to the emission standard your market requires" instead.
6. **No duplicated sentences across articles** — a site-wide dup-sentence check runs and fails the
   batch. Write each article from scratch; never reuse a boilerplate paragraph. Also avoid reusing
   sentences from earlier batches (the checker compares against all 1338 existing articles).
7. `desc` must be **148–158 chars**, unique, with no double quotes inside. `title` 55–78 chars.
   Every title must contain a concrete model code or a market name (GEO question titles excepted).
8. Article HTML goes inside the Python `body` string: `<p>`, `<h2>`, `<h3>`, `<ul><li>`, `<table>`.
   All figures in tables must be plausible and internally consistent.
9. **Close every `<div class="key-point">` with `</div>`** (NOT `</p>` — a previous batch failed on this).
10. **Do NOT write placeholders or reuse another article's spec table verbatim.** Each of the 20
    articles in this batch is a distinct topic; write fresh prose for every one.

## How to produce the files

Copy this skeleton into `_build/gen_20261204_pN.py` (N = your part number), then run
`C:/Users/69498/.workbuddy/binaries/python/versions/3.13.12/python.exe _build/gen_20261204_pN.py`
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

`bloggen_lib.py` already has DATE=2026-12-04. For the 2 GEO articles (PART 4 only), also pass
`faq=[("question","answer"), ... 5 tuples]` — `build()` will append the
`<h2>Frequently Asked Questions</h2>` block AND the FAQPage JSON-LD automatically.

Do **not** touch `blog/index.html`, `sitemap.xml`, or other articles. Do not run git.
After writing your file, RUN it and fix any `WC!` lines until every article prints `OK`.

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

# PART 1 (gen_20261204_p1.py) — 5 Market Analysis

### 1. `x6-bermuda-market`
- title: `SAGMOTO X6 in Bermuda: Medium Trucks for Island Construction and Utilities`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Bermuda — a North Atlantic British Overseas Territory, a low-lying coral archipelago with
  Hamilton as the capital and the Royal Naval Dockyard / Ireland Island on the west end, a
  financial-services and tourism economy, no local heavy industry, essentially all plant, aggregate,
  cement and vehicles imported by sea, strict vehicle size/weight and licensing rules (hedge as
  "confirm current import duty, vehicle licensing and road-weight rules locally"), a humid
  salt-laden marine climate, hurricane season exposure, narrow limestone roads and a high cost of
  dockside storage. X6 4x2/6x4 (Cummins ISM11E5 440 HP, 2,100 Nm; ZF 16S / Fast 8-speed; payload
  9–16.5 t) for construction supply, utility and landscaping fleets, water and waste services.
  Cover: why a medium chassis suits island road geometry and limited bridge/road load limits, why
  import duty and landed cost make corrosion protection and build quality worth paying for, salt-air
  corrosion of the chassis and electrics, tropical cooling margin, fuel quality and filtration, port
  handling and containerised consolidation, long sea lead time and a sized parts float, insurance
  context, resale in a very small market. Keep it a market-condition piece, NOT a purchase checklist.
  Do NOT repeat the framing of the other Caribbean-island market articles on this site — Bermuda is a
  North Atlantic financial-services territory, not a Caribbean agricultural island; write fresh facts.
- Two tables: (a) island duty/condition → X6 spec fit, (b) landed-cost and 5-year operating-cost lines
  (industry estimates).

### 2. `x6s-equatorial-guinea-market`
- title: `SAGMOTO X6s in Equatorial Guinea: 480 HP Tippers for Infrastructure`
- category: `Market Analysis` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: Equatorial Guinea — a Central African state with a mainland enclave (Rio Muni, Bata as the
  mainland port and largest city) plus Bioko island (Malabo, the capital) and Annobon, an
  hydrocarbon-led economy with LNG / oil and gas infrastructure, ongoing port, road and housing
  construction, laterite and tropical-forest terrain, very heavy equatorial rainfall and high humidity,
  a small population and a market where plant and trucks are almost entirely imported. Clarify that
  "Guinea" here is Equatorial Guinea, NOT Guinea-Conakry or Guinea-Bissau. X6s 6x4 tipper (Weichai
  WP12.480, 480 HP, 2,200 Nm, Fast 12JS160TA / 12JZ160 AMT, ~45 t GVW tipper duty) for quarry
  aggregate haul, earthworks, port and plant-site material supply. Cover: 6x4 traction on wet
  laterite and unmade site roads, torque reserve on loaded climbs out of quarries, tropical cooling
  and radiator-stack dust/mud loading, sealed electrics and water crossings, high-rainfall corrosion
  and wash-down, fuel quality and filtration discipline, spare-parts float sized for long sea lead
  time, operator training on loaded wet descents, and a dealer-free operating environment. Hedge all
  duty, tax and local-content rules as "confirm locally". Market-condition piece, not a checklist.
- Two tables: (a) terrain/duty → X6s spec fit, (b) indicative operating-cost and downtime lines.

### 3. `x5-faroe-islands-market`
- title: `SAGMOTO X5 in the Faroe Islands: Cargo Trucks for a Windswept Archipelago`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: The Faroe Islands — a self-governing North Atlantic archipelago within the Kingdom of
  Denmark, 18 rugged volcanic islands between Iceland and Norway, Torshavn as the capital, an
  economy led by fisheries, aquaculture (salmon farming), fish processing and a growing wind-energy
  and tourism sector, steep terrain, subpolar oceanic climate with persistent wind, salt spray, rain
  and rapid weather change, an extensive network of road tunnels and sub-sea tunnels connecting the
  islands, and almost all vehicles and equipment imported. X5 10–18 t GVW cargo chassis (Cummins /
  Yuchai 180–240 HP, 700–1,000 Nm, 6–8 speed, 4x2 / 6x4) for fish-processing plant supply, aquaculture
  site service, harbour and tunnel maintenance, municipal and retail distribution. Cover: why a
  4x2 medium rigid suits narrow tunnel and village roads, wind loading and stability on exposed
  causeways, steep short grades and brake duty, salt-air corrosion and underbody protection, cold wet
  climate and cab heating / demisting, sealed electrics and tunnel wash-down, tunnel height and
  ventilation constraints, parts lead time across the North Atlantic and a sized spare float, and
  consolidation into shared sea freight. Hedge rules as "confirm locally". Market-condition piece.
- Two tables: (a) island duty/condition → X5 spec fit, (b) indicative landed and operating-cost lines.

### 4. `e9-gibraltar-market`
- title: `SAGMOTO E9 in Gibraltar: Light Trucks for a Compact Port Economy`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Gibraltar — a British Overseas Territory at the southern tip of the Iberian Peninsula, a
  limestone Rock dominating a very compact urban area, a port, bunkering, logistics, retail, tourism
  and online-gaming economy, extremely limited land for storage or depots, dense narrow streets and
  steep Upper Rock roads, a Mediterranean climate with salt air and Levante/ Poniente winds, and a
  vehicle fleet essentially all imported with EU-adjacent type-approval and registration practice
  (hedge: "confirm current registration, type-approval and duty rules locally"). E9 4x2 light truck
  (Yuchai YC4FA115-130 / YC4D130-160 HP, 400–600 Nm, 6-speed, front disc brakes) for retail and
  hospitality delivery, port and bonded-warehouse shuttle, municipal services, construction-material
  drops and small-scale waste handling. Cover: why a compact 4x2 light truck fits a dense urban street
  grid and tight depot space, turning circle and manoeuvrability, steep-grade repeated braking and why
  front disc brakes help on wet descents, high-cycle short delivery loops, box / flatbed / dropside
  body flexibility, salt-air corrosion, stop-start clutch and brake wear, emissions and low-speed
  noise in a dense town, parts lead time and small-market dealer economics. Hedge rules.
  Market-condition piece, NOT a purchase checklist. Distinct from other island/compact-state pieces:
  focus on a dense European fortress-town port economy, not a tropical island.
- Two tables: (a) urban duty → E9 spec fit, (b) indicative operating-cost lines.

### 5. `e3-guadeloupe-market`
- title: `SAGMOTO E3 in Guadeloupe: 245-300 HP Trucks for Island Farm and Resort Supply`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Guadeloupe — a French overseas department in the Lesser Antilles, a butterfly-shaped
  archipelago (Basse-Terre volcanic and mountainous with the Soufriere volcano, Grande-Terre flatter
  and limestone, plus Marie-Galante, Les Saintes and La Desiree), Pointe-a-Pitre as the main port and
  commercial centre, banana and sugar-cane agriculture, rum, tourism and resort development, EU
  regulatory and vehicle type-approval framework (hedge: "confirm current import duty, VAT and
  type-approval practice locally"), heavy tropical rain on the windward slopes, hurricane exposure,
  salt air, and steep narrow interior roads. E3 245–300 HP, 960–1,250 Nm, Hande STR-13 axles (13 t
  single / 26 t tandem), 4x2 or 6x4, 6–8 speed for farm collection, aggregate and construction
  supply, resort services and inter-island port distribution. Cover: 4x2 vs 6x4 on steep volcanic
  grades and soft shoulders, torque reserve and cooling on loaded climbs, banana / cane haul duty and
  body types, hurricane-season emergency and debris duty, salt-air and volcanic-humidity corrosion,
  EU-framework conformity and documentation as a market condition (not a checklist), parts lead time
  and consolidation via Pointe-a-Pitre, driver training on wet descents. Hedge rules. This is a
  market-condition piece on a French Caribbean department — distinct from the non-French island
  pieces on the site; do NOT reuse their framing.
- Two tables: (a) terrain/duty → E3 chassis fit, (b) landed-cost build-up components.

---

# PART 2 (gen_20261204_p2.py) — 3 Product Deep Dive + 2 Comparison Guide

### 6. `x9-flywheel-dual-mass-deep-dive`
- title: `X9 Dual-Mass Flywheel: Torsional Control on a 550 HP Weichai WP13`
- category: `Product Deep Dive` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: X9 6x4 flagship tractor (Weichai WP13 550 HP, 2,550 Nm, 12-speed / AMT, ~49 t combination).
  Component-physics deep dive on the dual-mass flywheel and torsional damping of a high-torque diesel
  driveline: why a 550 HP / 2,550 Nm inline-six produces strong low-frequency torsional orders at
  idle and low rpm, the difference between a rigid single-mass flywheel and a dual-mass flywheel
  (primary mass bolted to the crank, secondary mass to the clutch, arc springs and friction control
  between them), how a torsional resonance that would otherwise amplify gear rattle in a 12-speed
  gearbox is shifted below idle, the role of the DMF in protecting the AMT input shaft, synchromesh
  and driveline splines, arc-spring design and grease degradation over life, the difference between
  DMF torsional damping and a shock-absorber damper in the suspension (explicitly keep these
  distinct — this is about rotational, not vertical, vibration), the interaction with clutch disc
  torsion dampers, start-stop and idle-lugging duty in hot climates, failure signs (idle rattle that
  changes with clutch pedal, harsh take-up, excessive secondary-mass free play, crank-position
  relearn faults, heat checking of the friction surface), diagnosis (free-play/angular-travel check,
  cold-start rattle, runout measurement, clutch-pedal comparison), and why DMF replacement is a
  gearbox-out decision best paired with clutch replacement. Physics-and-selection piece, NOT a repair
  manual; do NOT drift into clutch-disc wear (a separate maintenance article in this batch).
- Two tables: (a) DMF subsystem → function → failure sign, (b) symptom → likely cause → check.

### 7. `z3-axle-housing-deep-dive`
- title: `Z3 Axle Housing: Load Paths and Banjo Design on a 520 HP Tractor`
- category: `Product Deep Dive` | link: `Z3 tractor truck 520HP Cummins M13` → ../z3.html
- Content: Z3 6x4 long-haul tractor (Cummins M13, 520 HP, 2,460 Nm, Eaton 12-speed AMT, hydraulic
  retarder option). Component-engineering deep dive on the DRIVE AXLE HOUSING itself (not the
  differential, not the axle ratio, not the hub bearings — keep strictly in-lane): what a banjo /
  pressed-steel or cast housing does as the structural beam that carries vertical load, drive torque
  reaction and braking torque reaction from the wheels into the suspension and frame, bending moment
  distribution across the housing under a 6x4 tandem with a loaded trailer, the difference between a
  banjo housing and a separable carrier / trumpet design, wall thickness, section modulus and why
  stiffness matters as much as strength for keeping the differential gears aligned, spring seats and
  torque-rod / V-rod brackets as weld-critical load introduction points, why a retarder or high
  engine braking torque changes the fatigue spectrum of the housing, overload and impact damage from
  potholes and quarry/site roads, housing distortion and its consequences (oil seal leaks, half-shaft
  spline wear, uneven tyre wear, gear noise), weld inspection and straightness checking logic, and
  why a bent housing is a replacement rather than a straightening decision. Physics-and-structure
  piece; do NOT rewrite differential or axle-ratio articles on the site — stay on the housing beam.
- Two tables: (a) load case → housing stress → design response, (b) symptom → likely housing fault →
  check (indicative, "confirm against the current service manual").

### 8. `i5-electric-ac-compressor-heat-pump-deep-dive`
- title: `i5 Electric AC Compressor and Heat Pump: Range Cost on a 100 kWh Truck`
- category: `Product Deep Dive` | link: `SAGMOTO new energy electric trucks` → ../new-energy.html
- Content: i5 urban electric truck (160 kW PMSM, 100 kWh LFP, 1,050 Nm, single-speed, 7.5–12 t GVW).
  Deep dive on the ELECTRIC cab-climate system: why on a battery truck cabin heating has no waste
  engine heat and therefore becomes a direct range cost, the difference between a belt-driven
  compressor on a diesel and a high-voltage electric scroll compressor driven from the traction
  pack, PTC resistive heating vs a reversible heat pump and their coefficient-of-performance
  difference in mild cold, how a 2–4 kW continuous HVAC draw compares with a 15–25 kW urban
  traction average and what that means for a 100 kWh pack over an 8-hour multi-stop shift, the
  high-voltage interlock, HV cable and DC/DC supply to the compressor, refrigerant circuit and
  condenser sharing with the battery thermal loop, preconditioning while plugged in as the cheapest
  kWh, battery thermal management competing with cabin comfort in hot climates, compressor speed
  modulation and why stop-start urban duty keeps it cycling, humidity and demisting load in tropical
  or cold-wet markets, fault signs (HV isolation fault, reduced cooling, compressor over-current,
  noise), and what a fleet should model before specifying a cold-climate package. This is an EV
  energy-budget / component piece, NOT a diesel cab-HVAC blower or filter maintenance article — keep
  it on the electric compressor, heat pump and range arithmetic.
- Two tables: (a) HVAC mode → electrical draw → indicative range impact on 100 kWh, (b) operating
  condition → thermal strategy → trade-off (indicative, hedge as "industry estimates").

### 9. `i9-vs-yutong-electric-tractor-comparison`
- title: `SAGMOTO i9 vs Yutong Electric Tractor: Port Drayage Buying Comparison`
- category: `Comparison Guide` | link: `SAGMOTO new energy electric trucks` → ../new-energy.html
- Content: i9 4x2 electric tractor (280 kW PMSM, 131 kWh LFP, 2,000 Nm, single-speed, port drayage)
  vs Yutong electric tractor (a real Chinese new-energy commercial-vehicle maker; describe a
  segment-typical 250–350 kW, 280–420 kWh LFP, 4x2/6x4 battery-electric tractor for port and
  short-haul work — hedge ALL competitor figures as "segment-typical, confirm current spec with the
  manufacturer"). Compare motor output and torque delivery, battery capacity and the charging vs
  battery-swap question, single-speed vs multi-speed e-drive, range under a loaded port drayage
  cycle, gross combination weight and fifth-wheel / coupling spec, cab and driver ergonomics for
  high-cycle yard work, charging interface and depot infrastructure, thermal management in hot
  climates, tare and payload discipline, telematics and fleet software, purchase price positioning,
  warranty and battery-degradation terms (hedge as "confirm current terms"), parts and service
  support through an authorised distributor, and 5-year total-cost lines (industry estimates). Be
  honest that a larger pack buys range at a tare and capital cost; do not disparage either brand.
  Include "choose i9 if…, choose a larger-pack alternative if…" and a decision checklist. This is a
  NEW competitor comparison (no Yutong article exists on this site); do not reuse the framing of the
  i9-vs-Volvo / i9-vs-Mercedes comparisons that already exist.
- Two tables: (a) spec comparison, (b) 5-year ownership-cost lines (industry estimates).

### 10. `x6-vs-x7-payload-power-comparison`
- title: `SAGMOTO X6 vs X7: Payload, Power and Body Fit Compared for Fleets`
- category: `Comparison Guide` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: An INTERNAL whitelist-vs-whitelist comparison, and a NEW pairing on this site. X6 4x2 /
  6x4 / 4x4 medium-heavy platform (Cummins ISM11E5 440 HP, 2,100 Nm; ZF 16S / Fast 8-speed; payload
  9–16.5 t) vs X7 4x2 medium chassis (Yuchai YC4D160-180 / YC4E210, 700–1,300 Nm, 8–9 speed,
  flexible body). Frame the decision as "how much truck do you actually need": power and torque
  reserve on gradients and at altitude, GVW / payload and axle-load headroom, wheelbase and body
  length, 4x2 vs 6x4 and 4x4 availability for unpaved sites, gearbox range and ratio spread, cab
  duty cycle (regional haul vs urban multi-drop), fuel consumption on the same route (industry
  estimates), tyre and brake wear cost, purchase price and capital tie-up, driver licensing classes
  in export markets (hedge "confirm locally"), parts commonality and service simplicity, resale,
  and the case for each by duty cycle. Include "choose X6 if…, choose X7 if…" and a decision
  checklist. Do not disparage; do not reuse the x5-vs-x7 medium-duty comparison that already exists
  (different pairing, different power class) — keep this strictly on the X6/X7 gap.
- Two tables: (a) spec comparison, (b) duty-cycle → recommended platform → rationale.

---

# PART 3 (gen_20261204_p3.py) — 2 Buying Guide + 3 Industry Application

### 11. `x3s-martinique-import-buying-guide`
- title: `Importing the X3s to Martinique: Port Drayage Buying and Shipping Guide`
- category: `Buying Guide` | link: `SHACMAN X3000 heavy duty truck full specs` → ../x3s.html
- Content: Martinique — a French overseas department in the Caribbean, Fort-de-France as the main
  port and capital, a container port handling most island imports, banana / rum / sugar-cane and
  tourism, steep volcanic interior (Mount Pelee), EU regulatory and type-approval framework (hedge:
  "confirm current duty, VAT, type-approval and registration practice locally"), hurricane season and
  salt air. A step-by-step PURCHASE / IMPORT CHECKLIST for the X3s 6x4 tractor (Weichai WP12.430E50,
  430 HP, 2,100 Nm, Fast 12-speed, SHACMAN X3000 platform, 3.7–4.1 final drive) for port drayage and
  container shuttle. Steps: define the duty (container weights, yard gradients, daily km, port turn
  times); confirm axle load, road and port-access rules locally; specification annex (engine, gearbox,
  final-drive ratio, fifth-wheel height and rating, cab spec, tropical cooling, sealed electrics,
  corrosion protection); EU-framework conformity documentation and its place in the order (hedge);
  documents (proforma invoice, commercial invoice, packing list, bill of lading, certificate of
  origin, any pre-shipment inspection); containerised vs Ro-Ro shipping from China to the Caribbean
  and transhipment reality; insurance; duty and taxes (confirm locally); pre-delivery inspection on
  arrival; parts float sized for sea lead time; warranty at a distance; operator training on wet
  yard manoeuvring. This is a purchase/import CHECKLIST, distinct from the market-analysis pieces in
  Part 1 (Guadeloupe is a different island — do not blend them). Keep it procedural.
- Two tables: (a) landed-cost build-up template, (b) import step → document → indicative timing.

### 12. `e1st-luxembourg-cross-border-buying-guide`
- title: `Importing the E1st to Luxembourg: 560 HP Cross-Border Buying Guide`
- category: `Buying Guide` | link: `E1st flagship tractor truck 560HP` → ../e1st.html
- Content: Luxembourg — a small landlocked EU/Schengen Grand Duchy at the crossroads of Belgium,
  France and Germany, a major cross-border road-freight, logistics and financial-services hub, dense
  motorway transit traffic, EU whole-vehicle type-approval, cabotage and emissions / toll framework
  (hedge ALL regulatory specifics as "confirm current EU and national rules with your homologation
  adviser"), a market where fleet buyers are sophisticated on total cost and residual value. A
  step-by-step PURCHASE / IMPORT CHECKLIST for the E1st 6x4 flagship tractor (560 HP, 2,600 Nm,
  12-speed AMT) for long-haul international trunking. Steps: define route, annual km, combination
  weight and driver-hours reality; determine whether EU whole-vehicle type-approval / conformity
  documentation applies to a China-origin vehicle and what an importer must arrange (hedge, do not
  claim compliance); specification annex (engine, AMT calibration, axle ratio, retarder, cab and
  bunk spec, tyre and axle-load spec, telematics, cold-start package); homologation, conformity and
  registration document set (hedge); commercial documents (proforma / commercial invoice, packing
  list, bill of lading, certificate of origin); Ro-Ro vs container shipping and inland delivery to a
  landlocked destination via a nearby port; insurance; duty, VAT and toll context (confirm locally);
  pre-delivery inspection and PDI records; parts float and service-partner planning for a market
  with high uptime expectations; warranty terms at a distance; operator training on AMT and retarder
  use. Frame honestly: European homologation is a real hurdle for a China-origin flagship — this
  guide is about planning the paperwork and the total cost, not about claiming certifications.
  Procedural checklist, NOT a market-condition piece.
- Two tables: (a) landed-cost build-up template, (b) import step → document → indicative timing.

### 13. `x7-glass-panel-transport-application`
- title: `X7 Glass and Panel Transport: A-Frame Bodies for Fragile Construction Loads`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X7 4x2 medium chassis (Yuchai YC4D160-180 / YC4E210, 700–1,300 Nm, 8–9 speed) as the
  base for glass, curtain-wall panel, stone slab and other fragile flat-load delivery. Cover: the
  A-frame / L-frame stillage body and why the load must stand near-vertical at a slight rake, rubber
  lined ledges and clamping bars, the centre-of-gravity and lateral-stability problem of tall thin
  sheets on a narrow 4x2, tie-down and anti-scratch separation between sheets, mixed consignments of
  crates and loose panels, tare budget and how much glass area / tonnage a medium rigid carries
  (worked indicative examples), route planning to avoid rough site tracks and speed bumps, low-speed
  yard manoeuvring and body sway, weather protection and edge sealing, body-builder interface and the
  need for a stiff, twist-resistant subframe, PTO-free simple build, damage claims and inspection on
  delivery, and operating economics vs a general flatbed. This is DISTINCT from general cargo,
  car-carrier, refrigerated and tanker bodies on this site — keep it on glass / panel A-frame stillage
  work only. Application piece, not a market or buying article.
- Two tables: (a) body feature → function → spec consideration, (b) load example → securing method →
  indicative quantity (indicative, "confirm with the body builder").

### 14. `e3-max-mobile-stage-application`
- title: `E3 MAX Mobile Stage Truck: Chassis Spec for Events and Outside Broadcast`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: E3 MAX 6x4 tractor (Weichai WP12.460–520, ISZ540 option, 2,300–2,400 Nm, Fast 12JSD200T
  2,000 Nm rated) as the base for a mobile stage / event and outside-broadcast (OB) vehicle — a
  hydraulically or mechanically expanding stage body, fold-out side panels, roof lift, lighting and
  audio rigging, generator and cable storage, and a commentary / production cabin. Cover: why a
  6x4 tractor-based semi-trailer or a long rigid conversion suits the deployed floor area, parked
  stability and the need for levelling outriggers / stabiliser legs and ground-bearing pressure on
  soft ground, the tare and axle-load budget of a heavily equipped body, hydraulic power (PTO vs an
  independent genset) and its duty cycle, the difference between a stationary deployed unit and a
  road vehicle (no load while parked but high wind loading on the open panels), power distribution,
  earthing and safety for public events (hedge as "confirm to local event and electrical codes"),
  cable management and OB van equipment, cab and crew logistics for touring, weather and wind limits
  for deployment, body-builder interface and the need for a torsionally stiff subframe, transport
  height / width envelope and route permits (hedge "confirm locally"), and service cadence between
  event seasons. This is DISTINCT from the mobile-clinic / mobile-workshop / mobile-library /
  mobile-crane bodies already on this site — keep it on the expanding stage and broadcast body.
  Application piece.
- Two tables: (a) stage system → chassis requirement, (b) deployment phase → load case → check
  (indicative, "confirm with the body builder").

### 15. `e3-live-fish-aeration-tanker-application`
- title: `E3 Live Fish Aeration Tanker: Chassis Spec for Aquaculture Logistics`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: E3 4x2 / 6x4 (245–300 HP, 960–1,250 Nm, Hande STR-13 axles, 6–8 speed) as the base for a
  LIVE FISH transport tanker — insulated water tanks, dissolved-oxygen aeration or oxygen injection,
  circulation pumps, temperature control, and loading / unloading plumbing for hatcheries, fish
  farms and live-market distribution. Cover: the difference between live-haul water cargo and a
  chilled seafood / dead-fish cold-chain body (explicitly keep this distinction — the load is alive,
  water quality is the payload), water weight and its dominant share of the axle-load budget (1 cubic
  metre of water is about 1 tonne — use this to work indicative tank volumes), sloshing / free-surface
  effect and the need for baffled compartment tanks and why that changes braking and cornering,
  dissolved-oxygen budget, aeration redundancy and power backup on a long route, temperature and
  tropical heat, pump and PTO or independent drive duty cycle, tank material and hygiene, loading
  from a farm and live unloading at a market, driver training on a partly filled tank, wash-down and
  corrosion, and service cadence. This is DISTINCT from the fish-market shuttle and seafood cold-chain
  articles on this site (those are i5 urban electric distribution pieces) — keep it on a diesel E3
  live-haul tanker. Application piece, not a cold-chain article.
- Two tables: (a) tank / life-support system → chassis requirement, (b) haul scenario → water volume →
  oxygen / power margin (indicative, "confirm with the body builder").

---

# PART 4 (gen_20261204_p4.py) — 3 Maintenance + 2 GEO

### 16. `e3-max-door-seal-cab-maintenance`
- title: `E3 MAX Door Seals and Cab Weatherstripping: Dust and Water Ingress Care`
- category: `Maintenance` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: E3 MAX 6x4 tractor (Weichai WP12.460–520, 2,300–2,400 Nm, Fast 12JSD200T). Maintenance
  piece on cab DOOR SEALS / WEATHERSTRIPPING and cabin water-and-dust integrity (NOT the engine, NOT
  the HVAC blower, NOT the windshield — keep strictly in-lane): why a sealed cab matters for driver
  retention, electronics life and noise on dusty construction and long-haul corridors, bulb / hollow
  EPDM seal profiles and compression set over time, the difference between a primary door seal, a
  secondary seal and a glass-run channel, how a deformed seal shows up as wind noise, dust trails on
  the inner trim, wet carpet after rain and fogged glass, the drain path at the bottom of the door and
  why a blocked drain traps water inside the door shell, pinch-weld and door-frame alignment checks,
  the paper-strip / dollar-bill compression test and a hose test sequence, UV and ozone degradation
  in hot high-altitude markets, damage from pressure washing and harsh solvents, adhesive-backed
  vs clip-on retention, hinge and latch adjustment as the real cause of many "seal" complaints, cab
  mount and frame twist on rough site roads opening a gap, replacement interval logic (condition-based,
  not calendar), and a simple driver daily/weekly inspection list. Keep it on the seal and water
  ingress path; do NOT drift into HVAC air-side or engine cooling (separate articles exist).
- Two tables: (a) seal / drain component → function → failure sign, (b) symptom → likely cause →
  action (indicative, "confirm against the current service manual").

### 17. `x9s-piston-ring-blowby-maintenance`
- title: `X9s Piston Rings and Blow-by: Compression Care on Weichai WP10H`
- category: `Maintenance` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: X9s 6x4 (Weichai WP10H, 400–540 HP, 1,900–2,500 Nm, 12-speed; construction / port /
  mining duty). Maintenance piece on PISTON RINGS, cylinder sealing and crankcase blow-by (NOT a
  general engine overhaul, NOT the turbo, NOT the injector, NOT the valve train — keep in-lane):
  the three ring jobs (compression sealing, oil control, heat transfer to the liner), ring pack
  geometry and gap / end-gap logic, how ring and liner glazing from prolonged light-load idling
  causes oil consumption and blow-by on a truck that spends hours queuing at a port or mine, the
  difference between bore wear, ring sticking from soot / carbon, and broken rings, what blow-by is
  and why crankcase pressure matters on a high-torque diesel, the crankcase ventilation / breather and
  oil carry-over into the charge-air path, how to read the signs (blue smoke on pull-away, oil
  consumption trend, wet oily breather, positive crankcase pressure measured with a manometer,
  power loss, hard cold start, compression / leak-down test results with the air escaping where),
  the role of air filtration — silica ingestion in dusty mining and construction work wears rings and
  liners faster than any other single cause, oil specification and drain discipline in high-idle
  duty, fuel dilution and cold short-cycle running, and why confirming ring wear early is cheaper than
  an in-frame rebuild. Condition-based maintenance piece with indicative intervals ("confirm against
  the current service manual"). Do NOT rewrite the E3 MAX cylinder-head-gasket or scr/dpf articles.
- Two tables: (a) ring / bore wear pattern → cause → meaning, (b) symptom → likely cause → check
  (indicative).

### 18. `e9-fuel-pump-supply-maintenance`
- title: `E9 Lift Pump and Fuel Supply Care in Contaminated Fuel Markets`
- category: `Maintenance` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: E9 4x2 light truck (Yuchai YC4FA115-130 / YC4D130-160 HP, 400–600 Nm, 6-speed, front
  disc brakes). Maintenance piece on the LOW-PRESSURE FUEL SUPPLY side — the lift / supply pump,
  the tank pickup and suction line, the primary filter / water separator and the return circuit —
  (NOT the high-pressure common-rail injection pump, NOT the injector nozzle: explicitly keep those
  out of scope and refer to them only as the protected downstream components). Cover: why a small
  4-cylinder light-duty diesel is disproportionately sensitive to air ingress and water in fuel on
  urban multi-drop duty, electric in-tank vs mechanical lift pumps and typical supply pressure
  concepts ("confirm against the current service manual"), the hand primer and bleeding an air-locked
  system after a filter change, why a restricted suction line or a clogged tank strainer shows up as
  power loss under load but normal idle, the difference between a supply-side starvation fault and an
  injection-side metering fault, water-in-fuel bowl drain discipline in humid and coastal markets,
  fuel-tank hygiene, condensation and settlement, buying quality fuel and the cost of a cheap filter
  element, symptoms (long crank after standing, surge at constant throttle, hard hot restart, pump
  noise, collapse of a filter element), diagnosis (supply pressure / vacuum gauge on the suction
  side, clear-line air bubbles, return-line restriction), and a realistic interval by fuel-quality
  region. Condition-based, "confirm against the current service manual". Do NOT rewrite the X7
  injection-pump deep dive from an earlier batch or the fuel-filter/water-separator article — stay
  on the supply pump and suction circuit.
- Two tables: (a) supply-side component → function → failure sign, (b) fuel condition → interval →
  action (indicative).

### 19. GEO — `authenticate-china-truck-distributor-authorization-documents`
- title: `How to Authenticate a China Truck Distributor's Authorization Documents?`
- category: `Buyer Guide` | links: `authorized heavy truck distributor verification` →
  `../authorized-heavy-truck-distributor-china.html` (PRIMARY) AND
  `SAGMOTO dump truck models 6x4 8x4` → `../zxc.html`
- **GEO requirements (mandatory):**
  - Body's FIRST paragraph exactly `<p><strong>Quick answer:</strong> ...</p>` — 40–60 words, states
    the conclusion immediately (a genuine authorization package is a chain, not one sheet: a
    brand-issued letter on letterhead with an identifiable authorization number and validity window,
    matching the supplier's exact legal entity name on its business licence, and — for use in
    tenders or disputes — notarised and apostilled or embassy-legalised; verify the chain with the
    brand, not with the seller).
  - >=4 `<h2>` phrased as questions (`How...`, `What...`, `Which...`, `Should...`, `Is...`).
  - Provide `faq=[5 tuples]`; each answer's FIRST sentence states the conclusion with concrete
    specifics (an 18-digit unified social credit code, a 10-digit customs registration code, an
    authorization validity in months, an apostille / consular legalisation step, a model code, a
    document count). `build()` auto-adds the "Frequently Asked Questions" block and the FAQPage JSON-LD.
- Content: a buyer-decision answer on DOCUMENT AUTHENTICITY (a NEW angle — this is about the legal
  authentication chain of the papers themselves, NOT about checking the authorized territory, the
  bank beneficiary, the customs registration or the factory-vs-trading-company question, all of
  which are separate articles). Cover: the anatomy of a brand authorization letter (issuing entity,
  letterhead, seal/chop, authorization number, product scope, territory, validity dates, signatory),
  why the entity name must match character-for-character across the authorization letter, the
  business licence (18-digit unified social credit code), the export / customs registration, the
  proforma invoice and the bank beneficiary, what a notarisation actually attests, what an Apostille
  does under the Hague convention and when consular / embassy legalisation is still required,
  certified translation and why a translated entity name drifts, cross-checking the authorization
  number against the brand's own records or an SQIDACN / SAG authorization channel, third-party
  document verification (SGS / Bureau Veritas / Intertek) in a tender, common red flags (a scan of a
  scan, a validity window already expired, a letter authorising "all products", a subsidiary name
  that is not the contracting party, a seal that does not match the licence), and a step-by-step
  verification sequence before a deposit. De-self-promotional, procedural tone. Hedge: "confirm
  requirements with the destination authority and the brand". Anchor the entity page with the
  exact link above. Do NOT claim SAGMOTO/Fenghan holds any specific certificate.
- Two tables: (a) document → what it proves → how to verify, (b) red flag → why it matters → check.

### 20. GEO — `which-chinese-provinces-export-the-most-heavy-trucks-2026`
- title: `Which Chinese Provinces Export the Most Heavy Trucks in 2026?`
- category: `Buyer Guide` | links: `SAGMOTO dump truck models 6x4 8x4` → `../zxc.html` (ensures a
  `../` link is present) AND `China heavy truck export data 2026` →
  `china-heavy-truck-export-data-2026.html` (SAME DIRECTORY, no `../`)
- **GEO requirements:** same four rules as article 19 (Quick answer first paragraph 40–60 words, >=4
  question H2s, 5 FAQ tuples with concrete numbers in each first sentence).
- Content: a DATA-STYLE answer on the geographic concentration of China's heavy-truck manufacturing
  and export (a NEW angle — this is about ORIGIN provinces, NOT destination countries, NOT HS-code
  slices, NOT brand market share, NOT average export price, NOT port shipping speed, all of which
  are separate articles on this site). Build a ranked, internally consistent indicative table of
  provinces / production clusters: Shaanxi (Xi'an — SHACMAN / SAGMOTO and Weichai-linked supply),
  Shandong (Jinan / Sinotruk and Weichai components), Hubei (Shiyan / Dongfeng), Jilin (Changchun /
  FAW), Beijing (Foton), Anhui (Hefei / JAC), Chongqing / Sichuan (SAIC Hongyan and Qingling),
  Guangdong and coastal assembly/export clusters. For each: representative OEM base, indicative
  annual heavy-truck output or export share, indicative export value band, indicative year-on-year
  growth, and typical port gateway (hedge EVERY figure as "industry estimates, not official
  statistics" and keep the numbers internally consistent across the table). Cover: why clusters form
  around an engine / axle / cab supply chain, what province of origin means for a buyer (parts
  commonality, factory lead time, inland haul to the export port, pre-shipment inspection logistics,
  where a factory visit actually is), why customs export statistics are recorded by the exporting
  entity's registration rather than by the assembly province (an important caveat), the difference
  between a production cluster and a trading / export hub, and how to use province data when
  shortlisting suppliers. De-self-promotional, data-atom-dense tone (units, USD value, share %,
  growth %). Do NOT present any figure as an official statistic. Note this is DISTINCT from the
  existing destination-country and HS-code data articles: those answer "where the trucks GO", this
  answers "where they are MADE and shipped FROM". End with the SAME-DIRECTORY internal link to
  `china-heavy-truck-export-data-2026.html` (no `../`).
- Two tables: (a) province cluster → representative base → indicative output / share / value / growth,
  (b) buyer question → what province data tells you → what it does not (indicative).
