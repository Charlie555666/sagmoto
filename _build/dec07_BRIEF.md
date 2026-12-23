# BRIEF — 2026-12-07 batch (20 articles) for sagmoto-trucks.com/blog

You are writing **5 English B2B articles** for a Chinese heavy-truck exporter's blog (SAGMOTO brand).
Audience: overseas fleet owners, dealers, importers. Tone: technical, specific, commercially useful.
No hype, no "in today's fast-paced world", no "as we wrote before". Push SAGMOTO as the brand throughout.
This is a 54th consecutive batch — 1358 articles already exist. **Every sentence must be fresh**, never
reuse boilerplate from other articles. A site-wide duplicate-sentence checker runs against ALL existing
articles and fails the batch on any reused sentence.

## Hard rules

1. **Model whitelist — only these 14:** X3s, E3, E3 MAX, X6, X6s, X7, X9, X9s, E9, i9, E1st, Z3, X5, i5.
   **NEVER** write E5, E6, E7, X4, X8, i6, i7, Z5, "E3 Max Pro" or any other model code. Comparisons may
   only be whitelisted-model vs whitelisted-model, or vs a *real* competitor (Yutong, SHACMAN X3000,
   FAW, HOWO, Scania, Volvo, DAF, MAN, Mercedes, Isuzu, Hino, Foton, Kamaz, Tatra, JAC, Dongfeng, etc.).
   A banned model anywhere in the file fails the whole batch. "SHACMAN X3000" is a REAL legacy platform
   (basis of the X3s page) and is allowed only as a comparison baseline — never as a SAGMOTO model.
2. **Length: 1700–1880 words** in the `body` string (target ~1770). The generator prints word counts —
   if it prints `WC!`, adjust and regenerate. Body must be >=1500 words after tag-stripping.
3. **Every article needs:** >=2 `<table>` (each with a `<tr><th>` header row), >=2
   `<div class="key-point">...</div>` boxes (CLOSE WITH `</div>` NOT `</p>`!), 8–12 `<h2>` sections,
   and 1–2 internal keyword links (EXACT anchor text from the table below) inside ordinary paragraphs.
4. **No CJK characters anywhere. No non-ASCII in slug/title/desc** (straight ASCII apostrophes/hyphens
   only). No image placeholders, no "TODO". Hedge market stats with "industry estimates", "typical",
   "in most export markets" — never present an invented figure as an official statistic.
5. **Don't claim certifications or emissions compliance the trucks don't have.** Say "engine options
   that can be calibrated to the emission standard your market requires" instead. Hedge all duty, tax,
   type-approval, homologation, weight-limit and licensing rules as "confirm current rules locally".
6. **No duplicated sentences across articles.** Write each article from scratch; never reuse a
   boilerplate paragraph, table-intro sentence, or CTA-adjacent closing line from another article.
7. `desc` must be **148–158 chars**, unique, with no double quotes inside. `title` 55–78 chars.
   Every title must contain a concrete model code or a market name (the 2 GEO question titles excepted).
8. Article HTML inside the Python `body` string: `<p>`, `<h2>`, `<h3>`, `<ul><li>`, `<table>`.
   All figures in tables must be plausible and internally consistent. Each of the 20 articles is a
   DISTINCT topic — write fresh prose for every one; DO NOT reuse another article's spec table verbatim.
9. **Two tables per article**, both with a `<tr><th>` header row. Second table usually a cost / decision /
   diagnostic matrix (industry estimates, hedged). Make column headers and cell text genuinely DIFFERENT
   across the 20 articles — do not copy a table template's intro sentence.
10. **Close every `<div class="key-point">` with `</div>`** (NOT `</p>` — a previous batch failed on this).

## How to produce the files

Copy this skeleton into `_build/gen_20261207_pN.py` (N = your part number), then run
`C:/Users/69498/.workbuddy/binaries/python/versions/3.13.12/python.exe _build/gen_20261207_pN.py`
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

`bloggen_lib.py` already has DATE=2026-12-07. For the 2 GEO articles (PART 4 only), also pass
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
**Every article needs at least ONE `../`-prefixed internal link in the body** (the verifier requires it).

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

# PART 1 (gen_20261207_p1.py) — 5 Market Analysis

### 1. `x9s-reunion-market`
- title: `SAGMOTO X9s in Reunion: 6x4 Trucks for a Volcanic Indian Ocean Island`
- category: `Market Analysis` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: Reunion — a French overseas department/prefecture in the Indian Ocean east of Madagascar,
  volcanic (Piton de la Fournaise active volcano, Piton des Neiges), steep interior, a single coastal
  ring road (Route des Tamarins / RN1), Saint-Denis as prefecture, Le Port as the main cargo harbour,
  sugar-cane agriculture, tourism, a French/EU regulatory and type-approval framework (hedge:
  "confirm current import duty, VAT, type-approval and registration practice locally"), cyclone
  season, tropical marine humidity and salt air, and essentially all vehicles/plant imported by sea
  with long lead times. Clarify Reunion is NOT Mauritius (a separate island nation ~200 km away).
  X9s 6x4 (Weichai WP10H, 400–540 HP, 1,900–2,500 Nm, 12-speed; construction/port/mining duty) for
  quarry aggregate haul, road works, port supply and municipal/utility fleets. Cover: why a 6x4 rigid
  suits steep volcanic grades and quarry cycles, torque reserve and engine braking on loaded descents,
  cyclone-season debris/emergency duty, tropical cooling and radiator dust/mud loading, salt-air
  corrosion and sealed electrics, import/landed-cost through Le Port, containerised consolidation,
  a sized parts float for long sea lead time, driver training on wet grades, insurance and resale in a
  small market. Market-condition piece, NOT a purchase checklist. Do NOT reuse the framing of the other
  island market articles on this site — Reunion is a French volcanic department with an EU framework.
- Two tables: (a) island duty/condition → X9s spec fit, (b) indicative landed-cost and 5-year
  operating-cost lines (industry estimates).

### 2. `x7-puerto-rico-market`
- title: `SAGMOTO X7 in Puerto Rico: Medium Trucks for Island Distribution`
- category: `Market Analysis` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: Puerto Rico — a Caribbean island and unincorporated US territory (Estado Libre Asociado),
  San Juan as capital and principal port (Port of San Juan), a US federal regulatory/DOT/FMVSS and
  highway framework (hedge: "confirm current FMVSS, EPA, registration and duty/tax rules locally —
  a China-origin vehicle may not be homologated for US roads without substantial work; treat this as a
  market-condition study, not a claim of compliance"), pharmaceutical and medical-device manufacturing,
  electronics, rum, tourism and a dense retail/wholesale distribution network, hurricane exposure,
  mountainous interior (Cordillera Central) and coastal plains, humid tropical salt air, and a vehicle
  fleet supplied largely by sea from the US mainland. X7 4x2 medium chassis (Yuchai YC4D160-180 /
  YC4E210, 700–1,300 Nm, 8–9 speed, flexible body) for urban multi-drop, retail and hospitality
  supply, port drayage of light cargo, municipal services and light construction delivery. Cover: why a
  4x2 medium rigid fits dense urban and port geometry, turning circle and low-speed control, high-cycle
  short delivery loops, box / flatbed / dropside body flexibility, hurricane-season emergency and debris
  duty, salt-air corrosion, stop-start clutch and brake wear, fuel quality and filtration, parts lead
  time and a sized float, and the honest regulatory hurdle. Market-condition piece, NOT a checklist.
  Distinct from the French/EU island pieces: focus on a US-territory regulatory framework.
- Two tables: (a) urban/island duty → X7 spec fit, (b) indicative operating-cost lines.

### 3. `e3-max-romania-market`
- title: `SAGMOTO E3 MAX in Romania: 520 HP Tractor for Black Sea Freight`
- category: `Market Analysis` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: Romania — an EU member state in southeastern Europe, Bucharest the capital, the Carpathian
  arc across the centre, the Danube and Danube–Black Sea Canal, Constanta as the largest Black Sea port,
  a growing motorway network (A1/A2/A3) and a large road-freight / logistics and automotive-manufacturing
  sector, continental climate with hot summers and cold snowy winters, and EU whole-vehicle
  type-approval, cabotage, toll and emissions framework (hedge ALL regulatory specifics as "confirm
  current EU and national rules with your homologation adviser"; do NOT claim a China-origin truck
  meets EU WVTA). E3 MAX 6x4 tractor (Weichai WP12.460–520, ISZ540 option, 2,300–2,400 Nm, Fast
  12JSD200T 2,000 Nm rated) for long-haul trunking, Constanta port container trunking and cross-border
  freight. Cover: torque reserve on Carpathian grades, gearbox ratio spread and engine/retarder braking
  on long descents, cold-start and winter package, cooling margin in summer, axle-load and gross-weight
  rules (confirm locally), emissions/homologation as a real hurdle for a China-origin truck (be honest),
  fuel quality and filtration, telematics and tolling expectations, tyre and brake wear, driver
  comfort over long hours, a parts/service-partner plan for EU uptime expectations, and total-cost
  sophistication of EU fleet buyers. Market-condition piece, NOT a purchase checklist.
- Two tables: (a) route/climate condition → E3 MAX spec fit, (b) 5-year ownership-cost lines
  (industry estimates).

### 4. `i5-mayotte-market`
- title: `SAGMOTO i5 in Mayotte: Electric Trucks for a Small Indian Ocean Island`
- category: `Market Analysis` | link: `SAGMOTO new energy electric trucks` → ../new-energy.html
- Content: Mayotte — a French overseas department in the Comoros archipelago in the Mozambique Channel
  (between Madagascar and the African mainland), Grande-Terre and Petite-Terre, Mamoudzou as
  prefecture, Dzaoudzi on Petite-Terre, a lagoon and coral reef, a young population, an economy led by
  public services, construction, agriculture (ylang-ylang, vanilla) and a growing retail/distribution
  sector, a French/EU regulatory framework (hedge: "confirm current import duty, VAT, type-approval and
  registration practice locally"), tropical marine heat and humidity, salt air, a small isolated grid
  with constrained and relatively costly electricity, short daily distances, and essentially all vehicles
  and equipment imported by sea with long lead times. Note Mayotte is distinct from the independent
  Comoros (Moroni/Grande Comore) nearby — do not blend them. i5 7.5–12 t GVW urban electric truck
  (160 kW PMSM, 100 kWh LFP, 1,050 Nm, single-speed) for municipal and retail distribution, port and
  ferry-terminal shuttle, waste and utility work, and institutional fleets. Cover: why short island
  routes suit a 100 kWh battery, charge-window/overnight depot charging against a constrained island
  grid and the case for scheduled charging or solar-assisted depot supply, range arithmetic on a humid
  hilly multi-stop loop, regenerative braking ondescents, HVAC/demisting load in tropical humidity,
  salt-air corrosion of HV connectors and the pack enclosure, grid/power-quality and charger
  logistics, total-cost vs diesel when fuel is imported by sea, sparse service infrastructure and a
  parts/training float, and resale in a very small market. Market-condition piece, NOT a checklist.
  Keep it on the EV energy/grid economics of a small island — distinct from the i5 mainland-city pieces.
- Two tables: (a) island duty/grid condition → i5 attribute that matters, (b) indicative energy and
  ownership-cost lines (industry estimates).

### 5. `x6s-jordan-market`
- title: `SAGMOTO X6s in Jordan: 480 HP Tippers for Phosphate and Port Haul`
- category: `Market Analysis` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: Jordan — a mostly arid Middle Eastern kingdom, Amman the capital, Aqaba as the only seaport
  on the Red Sea (Gulf of Aqaba), a desert plateau with the Jordan Rift Valley/Dead Sea depression,
  an economy led by phosphate mining and fertilisers, potash, cement, construction, logistics and the
  Aqaba Special Economic Zone, very hot dry summers, cold desert nights, dust and occasional flash
  floods, limited water, and a vehicle fleet almost entirely imported. X6s 6x4 tipper (Weichai
  WP12.480, 480 HP, 2,200 Nm, Fast 12JS160TA / 12JZ160 AMT, ~45 t GVW tipper duty) for quarry and
  phosphate aggregate haul, earthworks, cement/plant-site supply and Aqaba port material moves.
  Cover: 6x4 traction on loose desert/gravel surfaces, torque reserve on loaded climbs out of pits,
  high-ambient cooling and radiator dust/sand loading, air filtration (silica dust is the top ring/liner
  wear cause), sealed electrics, fuel quality and filtration, water scarcity and wash-down discipline,
  engine braking on long grades to the Rift Valley, tyre heat on hot roads, spare-parts float sized for
  import lead time, operator training, and dealer-free operation. Hedge all duty/tax/local-content rules
  as "confirm locally". Market-condition piece, NOT a checklist. Distinct from GCC-oilfield pieces:
  focus on a phosphate/fertiliser and single-port Red Sea economy.
- Two tables: (a) terrain/duty → X6s spec fit, (b) indicative operating-cost and downtime lines.

---

# PART 2 (gen_20261207_p2.py) — 3 Product Deep Dive + 2 Comparison Guide

### 6. `e1st-intake-manifold-boost-deep-dive`
- title: `E1st Intake Manifold and Boost Distribution: Feeding a 560 HP Flagship`
- category: `Product Deep Dive` | link: `E1st flagship tractor truck 560HP` → ../e1st.html
- Content: E1st 6x4 flagship tractor (560 HP, 2,600 Nm, 12-speed AMT). Component-engineering deep dive
  on the INTAKE MANIFOLD and charge-air distribution (NOT the turbo, NOT the intercooler, NOT the EGR
  valve, NOT the air filter — keep strictly in-lane): what a plenum/manifold does as the distribution
  volume between the charge-air cooler outlet and the six cylinder ports, equalising boost pressure and
  EGR mixing across cylinders, plenum volume and its effect on transient boost response and turbo lag,
  runner length/shape and cylinder-to-cylinder air-fuel distribution, why uneven distribution shows up
  as one hot cylinder, smoke at high load and EGT spread, the charge-air temperature and density
  trade-off, integrated EGR introduction and mixing length, sensor ports (boost/MAP, intake air
  temperature), condensate and oil-mist accumulation from crankcase ventilation, soot/oil deposit buildup
  with EGR, gasket and flange sealing, thermal cycling and bolt-torque discipline, cast-aluminium vs
  fabricated/plastic-composite construction and why stiffness and heat soak matter, and the difference
  between a manifold distribution problem and a turbo/charge-air-cooler problem in diagnosis. Physics
  and selection piece, NOT a repair manual. Explicitly distinguish it from the intercooler / EGR-cooler /
  turbo articles elsewhere on the site.
- Two tables: (a) manifold subsystem → function → failure sign, (b) symptom → likely cause → check
  (indicative, "confirm against the current service manual").

### 7. `z3-belt-tensioner-accessory-drive-deep-dive`
- title: `Z3 Belt Tensioner and Accessory Drive: Protecting a 520 HP Cummins M13`
- category: `Product Deep Dive` | link: `Z3 tractor truck 520HP Cummins M13` → ../z3.html
- Content: Z3 6x4 long-haul tractor (Cummins M13, 520 HP, 2,460 Nm, Eaton 12-speed AMT, hydraulic
  retarder option). Component-engineering deep dive on the BELT TENSIONER and accessory (front-end)
  drive system (NOT the engine internals, NOT the cooling fan blade, NOT the alternator windings — keep
  in-lane): what a serpentine/poly-V front-end drive carries on a modern heavy diesel (alternator,
  water pump, air-brake compressor, fan drive, sometimes AC compressor), the torsional vibration a
  520 HP inline-six sends into the belt span at idle and on rapid throttle changes, spring-loaded
  automatic tensioner vs a fixed/idler-tensioned layout, the tensioner's damping role against belt
  flutter and harmonic whip, why too little tension slips and glazes while too much loads bearings,
  belt tracking and pulley alignment, arc of contact and wrap angle, the effect of a failing viscous fan
  drive or a seizing accessory on belt load, bearing grease degradation and heat in a hot engine bay,
  dust/salt contamination, failure signs (chirp on cold start, belt wander, tensioner arm oscillation,
  rhythmic squeal, edge fraying, glossy glazed ribs, accessory bearing noise), diagnosis (tensioner
  arm travel marks, belt deflection, removing the belt and spinning each pulley by hand, laser/straight-
  edge alignment check), and why a tensioner/belt service is best paired with a full front-end inspection
  on a long-haul truck. Physics-and-selection piece, NOT a repair manual. Distinguish it from the
  viscous-fan-drive and starter/alternator articles on the site.
- Two tables: (a) accessory-drive component → load/function → failure sign, (b) symptom → likely
  cause → check (indicative).

### 8. `x9-nox-sensor-scr-closed-loop-deep-dive`
- title: `X9 NOx Sensor and SCR Closed-Loop Control on a Weichai WP13`
- category: `Product Deep Dive` | link: `SAGMOTO tractor trucks prime mover` → ../qyc.html
- Content: X9 6x4 flagship tractor (Weichai WP13, 550 HP, 2,550 Nm, 12-speed/AMT, ~49 t combination).
  Component-engineering deep dive on the NOx SENSORS and SCR closed-loop dosing control (NOT the DPF,
  NOT the urea pump plumbing, NOT the EGR valve — keep in-lane): why a high-torque 550 HP diesel needs
  aftertreatment feedback, the difference between an upstream (engine-out) and downstream (tailpipe)
  NOx sensor and what each tells the ECU, the zirconia sensing cell and the difference between a NOx
  reading and a wideband O2/lambda reading, how the ECU closes the loop on AdBlue/DEF dosing (feed-
  forward from engine load + trim from the downstream sensor), ammonia slip and the trade-off between
  overdosing (NH3 slip, deposits) and underdosing (NOx exceedance), sensor warm-up/dew-point protection
  and why a cold-start strategy delays closed-loop control, cross-sensitivity and drift over life,
  contamination from soot/oil/coolant and fromsilicon, the difference between a sensor fault and a
  dosing/quality fault (DEF concentration, crystallised deposit, clogged injector), failure signs
  (derate/limp, high DEF consumption, DEF quality/NOx fault codes, failed regeneration, smell of
  ammonia at the pipe), diagnosis (live upstream/downstream NOx comparison, sensor plausibility at
  steady load, DEF refractometer check, harness/connector inspection), and why sensor replacement is a
  diagnosis-led decision rather than a parts-swap. Physics-and-control piece, NOT a repair manual.
  Distinguish it from the urea-pump, SCR/DPF and def-injector articles on the site.
- Two tables: (a) SCR closed-loop element → function → failure sign, (b) symptom → likely cause →
  check (indicative, "confirm against the current service manual").

### 9. `x3s-vs-z3-tractor-generation-comparison`
- title: `SAGMOTO X3s vs Z3: Old-School 430 HP vs Modern 520 HP Tractor`
- category: `Comparison Guide` | link: `SHACMAN X3000 heavy duty truck full specs` → ../x3s.html
- Content: An INTERNAL whitelist-vs-whitelist comparison and a NEW pairing on this site (no X3s-vs-Z3
  article exists). X3s 6x4 tractor (Weichai WP12.430E50, 430 HP, 2,100 Nm, Fast 12-speed manual,
  3.7–4.1 final drive, SHACMAN X3000 legacy platform) vs Z3 6x4 long-haul tractor (Cummins M13,
  520 HP, 2,460 Nm, Eaton 12-speed AMT, hydraulic retarder option). Frame it as "two generations of
  the same job": torque and horsepower reserve on long grades, manual vs automated-manual shift quality
  and driver fatigue on a 10-hour day, final-drive ratio and cruising rpm/fuel trade-off, engine braking
  and retarder on long descents, cab/bunk and NVH for long-haul, aftertreatment and emissions-
  calibration expectations (hedge: "engine options calibrated to the emission standard your market
  requires"), gross combination weight and fifth-wheel spec, driveline and axle-service simplicity,
  parts commonality and the value of a mature mechanical platform in a remote market, telematics,
  purchase price and capital tie-up, resale, and total cost by duty cycle (industry estimates). Include
  "choose X3s if…, choose Z3 if…" and a decision checklist. Be honest: the manual X3s wins on
  simplicity, field-serviceability and lower capital; the Z3 wins on driver comfort, torque and
  long-haul productivity. Do not disparage either; do NOT reuse the framing of the x9-vs-z3 or
  z3-vs-x9 comparisons that already exist — keep this strictly on the X3s/Z3 generational gap.
- Two tables: (a) spec comparison X3s vs Z3, (b) duty-cycle → recommended platform → rationale.

### 10. `x9-vs-i9-diesel-electric-flagship-comparison`
- title: `SAGMOTO X9 vs i9: 550 HP Diesel vs 280 kW Electric Tractor`
- category: `Comparison Guide` | link: `SAGMOTO new energy electric trucks` → ../new-energy.html
- Content: An INTERNAL whitelist-vs-whitelist comparison and a NEW pairing on this site (no X9-vs-i9
  article exists). X9 6x4 flagship diesel tractor (Weichai WP13, 550 HP, 2,550 Nm, 12-speed/AMT,
  ~49 t combination) vs i9 4x2 electric tractor (280 kW PMSM, 131 kWh LFP, 2,000 Nm, single-speed,
  port drayage). Frame it honestly as "they are not the same tool": the X9 is a long-haul 6x4 high-GCW
  tractor, the i9 a 4x2 short-range port/yard drayage tractor. Compare power delivery and torque curve
  (diesel torque band vs instant EV torque), drivetrain (12-speed/AMT vs single-speed e-drive),
  duty radius and the range/refuel vs recharge question, gross combination weight and axle layout
  (6x4 vs 4x2) and what that means for permitted loads, energy cost per km on a drayage cycle vs a
  line-haul cycle (industry estimates, hedge), depot charging/grid infrastructure and dwell-time
  opportunity charging, thermal management in hot climates, battery tare and payload discipline,
  noise/emissions in a port or urban yard, purchase price and capital tie-up, battery-degradation and
  warranty terms (hedge "confirm current terms"), parts/service support through an authorised
  distributor, and 5-year total-cost lines (industry estimates). Include "choose i9 if…, choose X9
  if…" and a decision checklist. Be honest that a 131 kWh pack suits short high-cycle yard work, not
  cross-country haulage; do not disparage either. Do NOT reuse the framing of the i9-vs-Volvo,
  i9-vs-Yutong or i9-vs-e9 comparisons that already exist — keep this on the diesel-6x4 vs electric-
  4x2 duty-cycle gap.
- Two tables: (a) spec comparison X9 vs i9, (b) 5-year ownership-cost lines (industry estimates).

---

# PART 3 (gen_20261207_p3.py) — 2 Buying Guide + 3 Industry Application

### 11. `e9-french-polynesia-import-buying-guide`
- title: `Importing the E9 to French Polynesia: Island Light-Truck Buying Guide`
- category: `Buying Guide` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: French Polynesia — a French overseas collectivity in the South Pacific made up of ~118
  islands across several archipelagos (Society Islands with Tahiti and Papeete the capital/main port,
  plus the Marquesas, Tuamotu, Gambier and Austral islands), an economy led by tourism, pearl farming,
  copra, fishing and public services, very long sea distances from supplier markets, a French/EU-
  framework regulatory and type-approval environment (hedge: "confirm current import duty, VAT,
  type-approval and registration practice locally"), tropical marine heat and salt air, cyclone
  exposure, and inter-island supply by coastal cargo vessel. E9 4x2 light truck (Yuchai
  YC4FA115-130 / YC4D130-160 HP, 400–600 Nm, 6-speed, front disc brakes) for urban provision delivery,
  hotel/resort supply, municipal work and light construction drops. A step-by-step PURCHASE / IMPORT
  CHECKLIST: define the duty (payload, daily km, stop count, island vs main-island use); confirm axle
  load, road and port-access rules locally; specification annex (engine, gearbox, body type, tropical
  cooling, corrosion protection, sealed electrics, front disc brakes); conformity/type-approval
  documentation and its place in the order (hedge); commercial documents (proforma invoice,
  commercial invoice, packing list, bill of lading, certificate of origin, any pre-shipment
  inspection); containerised vs Ro-Ro shipping and the reality of transhipment to a remote South
  Pacific destination; insurance; duty and taxes (confirm locally); inter-island onward transport;
  pre-delivery inspection on arrival; parts float sized for a long sea lead time; warranty at a
  distance; operator training on wet, narrow roads. Procedural CHECKLIST, distinct from the market-
  analysis pieces in Part 1 (Reunion/Mayotte are Indian Ocean, this is South Pacific). Do NOT blend them.
- Two tables: (a) landed-cost build-up template, (b) import step → document → indicative timing.

### 12. `x6s-pakistan-import-buying-guide`
- title: `Importing the X6s to Pakistan: 480 HP Tipper Buying and Shipping Guide`
- category: `Buying Guide` | link: `SAGMOTO dump truck models 6x4 8x4` → ../zxc.html
- Content: Pakistan — a large South Asian country with Karachi (Port Qasim / Karachi Port) and
  Gwadar as seaports, an extensive road-freight network and ongoing infrastructure, cement,
  construction and mining sectors, CPEC-related corridors, hot dusty plains, monsoon rain and flooding
  in the east, mountainous terrain in the north, and a price-sensitive market where duty, tax and
  import policy matter (hedge ALL regulatory/fiscal specifics as "confirm current duty, tax, import
  policy, axle-load and registration rules locally"). X6s 6x4 tipper (Weichai WP12.480, 480 HP,
  2,200 Nm, Fast 12JS160TA / 12JZ160 AMT, ~45 t GVW tipper duty). A step-by-step PURCHASE / IMPORT
  CHECKLIST: define the duty (quarry vs earthworks vs cement-plant supply, cycle time, gradients);
  confirm axle-load and gross-weight rules locally; specification annex (engine, gearbox choice,
  final-drive ratio, body/liner and tip geometry, high-ambient cooling, heavy-duty air filtration,
  sealed electrics, corrosion and dust protection, tyre spec); commercial and shipping documents
  (proforma invoice, commercial invoice, packing list, bill of lading, certificate of origin, any
  pre-shipment inspection / conformity programme — hedge); Ro-Ro vs containerised shipping to
  Karachi; insurance; duty, taxes and import policy (confirm locally); inland delivery from the port
  to the site; pre-delivery inspection and PDI records; opening parts float sized for lead time;
  warranty at a distance; operator training on loaded descents and dusty sites; and dealer/service
  planning. Procedural CHECKLIST, NOT a market-condition piece. Distinct from the Part 1 Jordan
  market-analysis piece (different country, procedural vs analytic).
- Two tables: (a) landed-cost build-up template, (b) import step → document → indicative timing.

### 13. `e3-mobile-showroom-application`
- title: `E3 Mobile Showroom Truck: Chassis Spec for Product Demonstrations`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: E3 4x2 / 6x4 (245–300 HP, 960–1,250 Nm, Hande STR-13 axles, 6–8 speed) as the base for a
  MOBILE SHOWROOM / product demonstration vehicle — a walk-in display body with side-opening or
  slide-out panels, glazing, interior display plinths and lighting, a small generator or shore-power
  connection, AV/product-demo equipment and a staff/reception area for roadshows, trade-day exhibits,
  dealer launches and rural market outreach. Cover: why a medium chassis suits a body that must be
  habitable when parked but road-legal in transit, the tare and axle-load budget of a glazed, fitted-out
  body, parked stability and levelling outriggers / stabiliser legs and ground-bearing pressure on
  soft ground, the difference between a stationary deployed unit (no payload while parked, but high
  wind loading on open panels) and a road vehicle, power distribution / shore power / genset and
  earthing safety for public events (hedge as "confirm to local event and electrical codes"), interior
  climate control and condensation in humid or hot markets, glazing and panel weight high up and its
  effect on centre of gravity and crosswind stability, body-builder interface and the need for a
  torsionally stiff subframe, transport height/width envelope and route permits (hedge "confirm
  locally"), access, stairs and public-safety layout, and service cadence between event seasons. This
  is DISTINCT from the mobile-stage / mobile-library / mobile-clinic / mobile-workshop / mobile-
  banking bodies already on this site — keep it on a walk-in product demonstration showroom, not a
  stage or a service vehicle. Application piece.
- Two tables: (a) showroom system → chassis requirement, (b) deployment phase → load case → check
  (indicative, "confirm with the body builder").

### 14. `x5-mobile-lab-application`
- title: `X5 Mobile Laboratory Truck: Chassis Spec for Field Testing`
- category: `Industry Application` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X5 10–18 t GVW cargo chassis (Cummins / Yuchai 180–240 HP, 700–1,000 Nm, 6–8 speed, 4x2 /
  6x4) as the base for a MOBILE LABORATORY / field-testing vehicle — an insulated walk-in body
  carrying analytical benches, sample-prep areas, sensitive instruments (spectrometers,
  chromatographs, microscopes, balances), fume extraction, clean power, temperature/humidity control,
  water and waste tanks, and a small crew area for environmental, agricultural, food-safety, mining
  or public-health field testing. Cover: vibration isolation of precision instruments (a balance or
  spectrometer cannot tolerate a rough track at working accuracy), why a torsionally stiff, well-
  damped subframe and a levelled parked platform matter, tare and axle-load budget of a heavy fitted
  body, clean/regulated electrical supply (genset vs shore power vs battery/inverter, and the harm of
  voltage dips to instruments), HVAC, humidity and dust control for instruments and samples, fume/
  extraction and sample/waste handling, water supply and grey-water containment, parked stability with
  outriggers, the difference between transporting instruments and operating them (transport locks,
  calibration after a rough road), route planning to avoid rough tracks, power/earthing and safety
  (hedge "confirm to local codes"), and service cadence. This is DISTINCT from the mobile-clinic /
  mobile-xray / mobile-library / mobile-workshop bodies on this site — keep it on analytical-field-
  testing instrumentation, not medical diagnosis or a workshop. Application piece.
- Two tables: (a) laboratory subsystem → chassis requirement, (b) operating phase → load/disturbance
  → mitigation (indicative, "confirm with the body builder").

### 15. `x6-mobile-command-center-application`
- title: `X6 Mobile Command Center: 4x4 Chassis for Emergency Coordination`
- category: `Industry Application` | link: `SAGMOTO off-road 4x4 mining trucks` → ../off-road-4x4.html
- Content: X6 medium platform (Cummins ISM11E5 440 HP / lighter ISD option, 2,100 Nm / 800–950 Nm
  light, ZF 16S / Fast 8-speed, 4x2 / 6x4 / 4x4, payload 9–16.5 t) as the base for a MOBILE COMMAND
  / communications-coordination vehicle — a walk-in body with operator workstations, radio and
  satellite/mast communications, display walls, an independent genset and UPS, and an antenna/mast
  system for emergency services, disaster response, large-site and utility incident coordination.
  Cover: why a 4x4 chassis earns its place when the incident is off-pavement (flood-damaged roads,
  quarry or wildfire tracks) and when a 4x2/6x4 suffices, the tare and axle-load budget of a heavy
  electronics-filled body, parked stability and levelling outriggers with a raised mast (wind loading
  on an extended antenna is a real overturning case), independent power (genset + UPS + battery
  buffer), grounding/earthing, electromagnetic compatibility between the high-power radio gear and the
  vehicle electronics, cable and mast management, HVAC for continuous electronics heat load and crew
  occupancy in hot climates, the difference between a deployed stationary unit and a road vehicle,
  body-builder interface and a torsionally stiff subframe, transport height/width envelope and permits
  (hedge "confirm locally"), and service cadence between deployments. This is DISTINCT from the
  emergency-rescue / fire-tender / ambulance bodies on this site — keep it on a communications-and-
  coordination command vehicle, not a rescue or firefighting appliance. Application piece.
- Two tables: (a) command system → chassis/power requirement, (b) deployment phase → load case →
  check (indicative, "confirm with the body builder").

---

# PART 4 (gen_20261207_p4.py) — 3 Maintenance + 2 GEO

### 16. `e9-glow-plug-cold-start-maintenance`
- title: `E9 Glow Plugs and Cold-Start Care on a 4-Cylinder Yuchai Diesel`
- category: `Maintenance` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: E9 4x2 light truck (Yuchai YC4FA115-130 / YC4D130-160 HP, 400–600 Nm, 6-speed, front disc
  brakes). Maintenance piece on GLOW PLUGS and the cold-start system (NOT the starter motor, NOT the
  battery/alternator, NOT the fuel-supply lift pump, NOT the injector — keep strictly in-lane): why a
  small 4-cylinder direct-injection diesel needs pre-heating on a cold morning (compression ignition
  and cold cylinder-wall quenching), what a glow plug does as a localised heated element in the
  pre-chamber/ combustion chamber, the difference between the older fixed-delay glow system and a
  modern ECU-controlled self-regulating plug with after-glow/post-heat for emissions and white-smoke
  control, the glow control module/relay and its timing logic against coolant temperature, how a single
  failed plug shows up as one-cylinder misfire, rough cold idle and white smoke that clears as the
  engine warms, the difference between a glow-plug fault and a battery/starter/cranking-speed fault
  (a slow crank on a cold morning can defeat otherwise good plugs), failure signs (long crank,
  white smoke on start-up, uneven idle when cold, glow warning lamp behaviour, hard start on one
  cylinder, increased cranking time), diagnosis (per-plug resistance check, current-draw/glow-module
  check, coolant-temp sensor plausibility, cranking voltage), carbon buildup and plug-tip damage,
  and a cold-climate operating routine (correct oil viscosity, battery condition, fuel anti-wax
  behaviour, avoiding repeated long cranks). Condition-based maintenance piece with indicative
  intervals ("confirm against the current service manual"). Do NOT rewrite the E1st winter-cold-start
  or the E9 lift-pump articles — stay on the glow-plug / pre-heat subsystem.
- Two tables: (a) cold-start subsystem → function → failure sign, (b) symptom → likely cause →
  check (indicative).

### 17. `z3-crankcase-breather-oil-separator-maintenance`
- title: `Z3 Crankcase Breather and Oil Separator: Managing Blow-by on Cummins M13`
- category: `Maintenance` | link: `Z3 tractor truck 520HP Cummins M13` → ../z3.html
- Content: Z3 6x4 long-haul tractor (Cummins M13, 520 HP, 2,460 Nm, Eaton 12-speed AMT). Maintenance
  piece on the CRANKCASE VENTILATION / breather and oil-separator (CCV) system (NOT piston rings or
  bore wear, NOT the turbo seals, NOT the intercooler — keep strictly in-lane; mention ring/bore wear
  only as the upstream cause of excess blow-by): why every diesel has some blow-by and why crankcase
  pressure must be managed on a high-BMEP 520 HP engine, the difference between an open road-draft
  breather and a closed crankcase ventilation system on an emissions-controlled engine, the oil-
  separator / coalescer's job of stripping oil mist out of the blow-by gas before it returns to the
  intake, what happens when the separator media loads up or the drain/check valve sticks (oil carry-
  over into the charge-air path and intercooler, oily residue at the turbo compressor, elevated
  crankcase pressure, oil weeping at seals, smoke), how sustained high crankcase pressure from worn
  rings/liners overwhelms a healthy breather, the interaction with idle-heavy long-haul or port
  queuing duty and cylinder glazing, cold-weather condensate and emulsion/sludge in the breather
  hoses and the mayonnaise-like residue it can form, failure signs (oil consumption trend, wet oily
  breather outlet, positive crankcase pressure measured with a manometer, oil in the charge-air pipes,
  weeping front/rear main seals, filter clogging), diagnosis (crankcase-pressure measurement,
  separator-element inspection and drain check, hose blockage/ice check, distinguishing it from turbo
  seal leakage), and why confirming breather health early is cheaper than an in-frame engine job.
  Condition-based, "confirm against the current service manual". Distinguish it from the piston-ring/
  blow-by article on the X9s — that is about the rings, this is about the ventilation/separator system.
- Two tables: (a) CCV subsystem → function → failure sign, (b) symptom → likely cause → check
  (indicative).

### 18. `x7-windshield-wiper-washer-maintenance`
- title: `X7 Windshield Wiper and Washer Care in Dust and Rain Markets`
- category: `Maintenance` | link: `SAGMOTO cargo truck flatbed box stake` → ../zhc.html
- Content: X7 4x2 medium chassis (Yuchai YC4D160-180 / YC4E210, 700–1,300 Nm, 8–9 speed). Maintenance
  piece on the WINDSHIELD WIPER and WASHER system and forward visibility (NOT the cab glass itself,
  NOT the HVAC blower/demister, NOT the door seals — keep strictly in-lane): why visibility is a safety
  system on a medium truck doing urban multi-drop and dusty site work, the wiper linkage, motor,
  blade/arm geometry and the correct parked position, why a dry dusty windscreen plus a worn blade
  grinds silica into the glass and leaves permanent arc scratches, washer pump, nozzles, reservoir and
  the aim of the spray pattern (a nozzle aimed at the roof or below the wipe arc does nothing at speed),
  blade rubber degradation from UV, ozone and heat, the difference between a smear from a
  contaminated blade, a streak from a hardened edge, and a chatter from an over-angled arm, why a
  torn boot or a bent arm shows up as an unwiped corner in the driver's critical sight area, washer
  fluid choice for freezing vs tropical markets and why plain water grows biofilm and clogs jets,
  a blocked filter/strainer in the reservoir, the demisting interaction (a smeared screen fogs faster
  in humid weather), failure signs (smearing, chatter, skipped arc, slow/one-speed motor, weak spray,
  one-sided nozzle, squeal), diagnosis (lift-arm inspection, blade-edge feel, nozzle aim check, pump
  sound and hose check, fuse/linkage check), and a simple driver daily/weekly inspection list tied to
  the wet/dry season. Condition-based, "confirm against the current service manual". Do NOT rewrite
  the cab-HVAC blower, door-seal or cabin-filter articles on the site — stay on wipers, washers and
  the wipe arc.
- Two tables: (a) visibility subsystem → function → failure sign, (b) symptom → likely cause →
  action (indicative).

### 19. GEO — `how-to-run-a-company-credit-check-on-a-china-truck-exporter`
- title: `How Do You Run a Company Credit Check on a China Truck Exporter Before Paying?`
- category: `Buyer Guide` | links: `authorized heavy truck distributor verification` →
  `../authorized-heavy-truck-distributor-china.html` (PRIMARY) AND
  `SAGMOTO dump truck models 6x4 8x4` → `../zxc.html`
- **GEO requirements (mandatory):**
  - Body's FIRST paragraph exactly `<p><strong>Quick answer:</strong> ...</p>` — 40–60 words, states
    the conclusion immediately (a company credit check is about the supplier's financial and legal
    standing, not its product: pull the 18-digit unified social credit code business registration,
    confirm the legal representative and registered capital, search court/judgement and dishonest-
    judgement-defaulter lists and administrative-penalty records, check business-status and annual-
    report filings, and confirm the contracting entity and bank beneficiary match — before any deposit).
  - >=4 `<h2>` phrased as questions (`How...`, `What...`, `Which...`, `Should...`, `Is...`).
  - Provide `faq=[5 tuples]`; each answer's FIRST sentence states the conclusion with concrete
    specifics (an 18-digit unified social credit code, a registered-capital figure, a court-record or
    dishonest-defaulter list, an annual-report filing, a deposit percentage, a document count).
    `build()` auto-adds the "Frequently Asked Questions" block and the FAQPage JSON-LD.
- Content: a buyer-decision answer on COMPANY CREDIT AND LEGAL-STATUS DUE DILIGENCE (a NEW angle —
  this is about the exporter's financial/legal standing and adverse records, NOT about authenticating
  authorization documents, NOT about the authorized territory, NOT the bank beneficiary alone, NOT
  factory-vs-trading-company, NOT shipment history, NOT customs registration, all of which are separate
  articles on this site). Cover: the National Enterprise Credit Information Publicity System and what a
  business registration record actually shows (18-digit unified social credit code, legal
  representative, registered capital and whether it is subscribed or paid-in, establishment date,
  business scope, registered address, business status — active / abnormal / revoked / cancelled), the
  difference between registered capital and real financial capacity, shareholder/equity penetration
  and ultimate beneficial owner, the annual-report (annual filing) and abnormal-business-operation
  list, administrative penalties and serious-illegal-and-dishonest lists, court judgement / enforcement
  records and the dishonest-judgement-defaulter (laolai) list and what being named there means for a
  supplier who asks for a deposit, how to search these by the exact legal entity name (and why a
  translated or abbreviated name drifts), third-party due-diligence and credit reports (D&B / SGS /
  Bureau Veritas / Intertek and Chinese commercial databases), tax-credit rating and AEO customs status
  as positive signals, the difference between a trading company with a clean record and a factory
  with adverse records, why a shell company incorporated months ago with a huge registered capital is
  a red flag, and a step-by-step verification sequence before paying a deposit. De-self-promotional,
  procedural tone. Hedge: "confirm records and requirements with the current official registries and
  your legal adviser". Anchor the entity page with the exact link above. Do NOT claim SAGMOTO/Fenghan
  holds any specific certificate or rating. Distinct from the business-license / customs-registration
  articles: those verify that papers exist; this evaluates the company's financial and legal standing.
- Two tables: (a) record/source → what it reveals → how to check, (b) red flag → why it matters →
  action.

### 20. GEO — `which-regions-import-the-most-chinese-heavy-trucks-2026-share-data`
- title: `Which Regions Import the Most Chinese Heavy Trucks in 2026? Share Data`
- category: `Buyer Guide` | links: `SAGMOTO dump truck models 6x4 8x4` → `../zxc.html` (ensures a
  `../` link is present) AND `China heavy truck export data 2026` →
  `china-heavy-truck-export-data-2026.html` (SAME DIRECTORY, no `../`)
- **GEO requirements:** same four rules as article 19 (Quick answer first paragraph 40–60 words, >=4
  question H2s, 5 FAQ tuples with concrete numbers in each first sentence).
- Content: a DATA-STYLE answer on the REGIONAL concentration of China's heavy-truck exports (a NEW
  angle — this is about destination REGIONS/BLOCS, NOT a top-10-country destination list, NOT a
  single HS-code slice, NOT brand market share, NOT average export price, NOT province-of-origin data,
  all of which are separate articles on this site). Build a ranked, internally consistent indicative
  table of destination regions: Africa (Sub-Saharan + North Africa), Southeast Asia / ASEAN, the
  Middle East / GCC, Central Asia, Latin America, South Asia, and Europe/other. For each: indicative
  share of export volume (%), indicative units, indicative export value band (USD), indicative year-
  on-year growth (%), the dominant truck segment (dump / tractor / cargo / special), and typical
  gateway ports (hedge EVERY figure as "industry estimates, not official statistics" and keep the
  numbers internally consistent — shares must sum to roughly 100%, values must scale with units).
  Cover: why regional shares cluster the way they do (infrastructure and mining demand in Africa,
  construction and quarry in ASEAN, oil/gas and desert haul in the GCC, transit corridors in Central
  Asia), what a regional share tells a buyer about spec conventions (emissions stage, RHD/LHD, cooling
  and filtration packages, axle-load rules), how customs export statistics are recorded by
  destination country and then aggregated into regions (an important caveat — a regional share is an
  aggregation, not a directly measured figure), the difference between a high-volume/low-value region
  and a low-volume/high-value one (unit price signals), and how to use regional data when shortlisting
  suppliers and planning parts/support. De-self-promotional, data-atom-dense tone (units, USD value,
  share %, growth %, segment). Do NOT present any figure as an official statistic. Note this is DISTINCT
  from the existing country-destination, HS-code, brand-share, average-price, and province-of-origin
  data articles: those answer "which countries / which codes / which brands / which provinces"; this
  answers "which regions / blocs, and what that implies for a buyer". End with the SAME-DIRECTORY
  internal link to `china-heavy-truck-export-data-2026.html` (no `../`) as the data-cluster hub.
- Two tables: (a) region → indicative share / units / value / growth / dominant segment, (b) buyer
  question → what regional data tells you → what it does not (indicative).
