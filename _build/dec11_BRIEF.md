# BRIEF — 2026-12-11 batch (20 articles) for sagmoto-trucks.com/blog

You are writing **5 English B2B articles** for a Chinese heavy-truck exporter's blog (SAGMOTO brand).
Audience: overseas fleet owners, dealers, importers. Tone: technical, specific, commercially useful.
No hype, no "in today's fast-paced world", no "as we wrote before". Push SAGMOTO as the brand throughout
(except the one DATA-style GEO article #20, which must stay neutral/third-person, no self-promotion).

## Hard rules

1. **Model whitelist — only these 14:** X3s, E3, E3 MAX, X6, X6s, X7, X9, X9s, E9, i9, E1st, Z3, X5, i5.
   **NEVER** write E5, E6, E7, X4, X8, i6, i7, Z5 or any other model code. Comparisons may only be
   whitelisted-model vs whitelisted-model, or vs a *real* competitor (Yutong, SHACMAN X3000, FAW,
   HOWO, Scania, Volvo, DAF, MAN, Mercedes, Isuzu, Hino, Foton, Kamaz, Tatra, JAC, Sinotruk, etc.).
   A banned model anywhere in the file fails the whole batch. "SHACMAN X3000" is a REAL legacy platform
   (the basis of the X3s page) and is allowed only as a comparison baseline — never as a SAGMOTO model.
2. **Length: 1700–1880 words** in the `body` string (target ~1770). The generator prints word counts —
   if it prints `WC!`, adjust and regenerate. Body must be >=1500 words after tag-stripping.
3. **Every article needs:** >=2 `<table>` (each with a `<tr><th>` header row), >=2
   `<div class="key-point">...</div>` boxes, 8–12 `<h2>` sections, and 1–2 internal keyword links
   (exact anchor text from the table below) inside ordinary paragraphs. **Close every key-point
   `<div>` with `</div>` — NOT `</p>`.** Every `<div>` opened must be closed (div-balance check runs).
4. **No CJK characters anywhere. No non-ASCII in slug/title/desc/keywords** (use straight ASCII
   apostrophes and hyphens only). No image placeholders, no "TODO". Hedge market stats with "industry
   estimates", "typical", "in most export markets" — never present an invented figure as an official
   statistic.
5. **Don't claim certifications or emissions compliance the trucks don't have.** Say "engine options
   that can be calibrated to the emission standard your market requires" instead.
6. **No duplicated sentences across articles** — a site-wide dup-sentence check runs and fails the
   batch against all 1429 existing articles. Write each article from scratch; never reuse a boilerplate
   paragraph or a paragraph-opening sentence from a same-type article (same model different market
   Market Analyses / Buying Guides are the classic trap). Every one of your 5 articles needs a
   distinct opening sentence, and don't reuse table-intro sentences either.
7. `desc` must be **148–158 chars**, unique, with no double quotes inside. `title` 55–78 chars.
   Use the EXACT titles listed in the master table below (they are pre-verified for length/uniqueness).
   Every title must contain a concrete model code or a market name (GEO question titles excepted).
8. Article HTML goes inside the Python `body` string: `<p>`, `<h2>`, `<h3>`, `<ul><li>`, `<table>`.
   All figures in tables must be plausible and internally consistent.
9. **Do NOT write placeholders or reuse another article's spec table verbatim.** Each of the 20
   articles in this batch is a distinct topic; write fresh prose for every one.

## How to produce the files

Copy this skeleton into `_build/gen_20261211_pN.py` (N = your part number), then run
`C:/Users/69498/.workbuddy/binaries/python/versions/3.13.12/python.exe _build/gen_20261211_pN.py`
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
    category="Market Analysis",  # from master table
    desc="...",                  # 148-158 chars
    keywords="SAGMOTO X9, ...",  # 5-7 comma-separated terms, ASCII only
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

`bloggen_lib.py` already has DATE=2026-12-11. For the 2 GEO articles (PART 4 only, #19 and #20),
also pass `faq=[("question","answer"), ... 5 tuples]` — `build()` will append the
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
**EVERY article needs at least ONE `../`-prefixed internal link in the body** (verifier requires it).
GEO #20 (data article) needs BOTH: `China heavy truck export data 2026` -> `china-heavy-truck-export-data-2026.html`
(same dir, NO ../) AND `SAGMOTO tractor trucks prime mover` -> `../qyc.html` (to satisfy the ../ rule).

## Master table — EXACT slug / title / category / required (anchor, href)

| # | slug | title | category | required internal link (anchor -> href) |
|---|---|---|---|---|
| 1 | x6-indonesia-market | SAGMOTO X6 in Indonesia: Medium-Duty Trucks for Archipelago Freight | Market Analysis | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 2 | i9-uae-market | SAGMOTO i9 in the UAE: Electric Tractors for Jebel Ali Port Drayage | Market Analysis | SAGMOTO new energy electric trucks -> ../new-energy.html |
| 3 | e3-turkmenistan-market | SAGMOTO E3 in Turkmenistan: Light Trucks for Karakum Desert Logistics | Market Analysis | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 4 | x9s-papua-new-guinea-market | SAGMOTO X9s in Papua New Guinea: 6x4 Trucks for Highland Mining | Market Analysis | SAGMOTO off-road 4x4 mining trucks -> ../off-road-4x4.html |
| 5 | z3-cameroon-market | SAGMOTO Z3 in Cameroon: 520 HP Tractors for Douala Corridor Haulage | Market Analysis | SAGMOTO tractor trucks prime mover -> ../qyc.html |
| 6 | e9-fuel-sender-level-gauge-deep-dive | SAGMOTO E9 Fuel Sender and Level Gauge: Diagnosis and Service Guide | Product Deep Dive | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 7 | x7-differential-lock-traction-deep-dive | SAGMOTO X7 Differential Lock and Traction: A Service Deep Dive | Product Deep Dive | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 8 | e1st-cab-tilt-pump-hydraulic-lift-deep-dive | SAGMOTO E1st Cab-Tilt Pump and Hydraulic Lift: Service Deep Dive | Product Deep Dive | E1st flagship tractor truck 560HP -> ../e1st.html |
| 9 | e1st-vs-e3-max-powertrain-spec-comparison | E1st vs E3 MAX: Comparing SAGMOTO Flagship Tractor Powertrains | Comparison Guide | SAGMOTO tractor trucks prime mover -> ../qyc.html |
| 10 | i5-vs-x9s-electric-urban-vs-mining-comparison | i5 vs X9s: SAGMOTO Electric Urban Truck vs Mining 6x4 Compared | Comparison Guide | SAGMOTO new energy electric trucks -> ../new-energy.html |
| 11 | x6s-suriname-buying-guide | Buying a SAGMOTO X6s in Suriname: Tipper Spec, Shipping and Duty | Buying Guide | SAGMOTO dump truck models 6x4 8x4 -> ../zxc.html |
| 12 | x3s-bosnia-buying-guide | Buying a SAGMOTO X3s in Bosnia: Spec, Import Duty and Delivery | Buying Guide | SHACMAN X3000 heavy duty truck full specs -> ../x3s.html |
| 13 | x5-road-marking-line-painting-application | SAGMOTO X5 Road-Marking Trucks: Line-Painting Application Guide | Industry Application | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 14 | e3-molasses-tanker-application | SAGMOTO E3 Molasses Tanker: Food-Grade Liquid Haulage Guide | Industry Application | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 15 | x6-mobile-generator-truck-application | SAGMOTO X6 Mobile Generator Trucks: Remote Site Power Guide | Industry Application | SAGMOTO off-road 4x4 mining trucks -> ../off-road-4x4.html |
| 16 | x9s-coolant-hose-expansion-tank-service | SAGMOTO X9s Coolant Hose and Expansion Tank: Leak Diagnosis | Maintenance | SAGMOTO dump truck models 6x4 8x4 -> ../zxc.html |
| 17 | z3-wheel-stud-hub-fastening-maintenance | SAGMOTO Z3 Wheel Stud and Hub Fastening: Inspection and Torque | Maintenance | Z3 tractor truck 520HP Cummins M13 -> ../z3.html |
| 18 | x5-battery-master-switch-maintenance | SAGMOTO X5 Battery Master Switch: Parasitic Draw and Service | Maintenance | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 19 | how-to-verify-a-chinese-truck-suppliers-vat-invoice-fapiao | How Do You Verify a Chinese Truck Supplier's VAT Invoice Before Paying? | Buyer Guide (GEO) | authorized heavy truck distributor verification -> ../authorized-heavy-truck-distributor-china.html |
| 20 | which-chinese-ports-ship-the-most-truck-exports-2026 | Which Chinese Ports Ship the Most Truck Exports in 2026? Volume Data | Buyer Guide (GEO) | China heavy truck export data 2026 -> china-heavy-truck-export-data-2026.html (NO ../) AND SAGMOTO tractor trucks prime mover -> ../qyc.html |

## GEO articles — additional hard rules (#19 and #20 ONLY)

- First body paragraph MUST start with `<p><strong>Quick answer:</strong> ...</p>` — 40–60 words,
  direct conclusion first, with at least one concrete number. (The `<strong>` tag is REQUIRED.)
- At least 3 question-form `<h2>` (Which / How / What / Should I / When / Why / Do / Is / Are / Can).
- Pass `faq=` with exactly 5 `(question, answer)` tuples. Each answer's FIRST sentence gives the
  conclusion and includes a concrete parameter (model / HP / tonnage / GVW / HS code / percentage /
  document field). Answers should be 2-3 sentences.
- A FAQPage JSON-LD is auto-added by the generator; do not add it manually.
- #20 is a **DATA article**: neutral, third-person, NO self-promotion in the body. Label all figures
  as "indicative estimates compiled from customs and industry data, confirm with a licensed customs
  broker". Include at least 2 tables full of data atoms (units, USD value, share %, YoY growth).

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

# PART 1 (gen_20261211_p1.py) — 5 Market Analysis (#1–#5)

Common: read 9-10. Each article is a market-condition study (not a sales checklist): demand drivers,
road/climate/duty constraints, which SAGMOTO platform fits and why, fleet sizing, parts and service
reality. Use a real duty/registration caveat phrased as "confirm locally". 2 tables each.
**Write five genuinely different opening sentences** — do not reuse openings or table-intro sentences
with the older articles on the same country (indonesia/uae/turkmenistan/papua/cameroon each already
have ONE article on a DIFFERENT model).

### 1. `x6-indonesia-market`
Cover: archipelago/inter-island freight, Java vs Sumatra vs Kalimantan vs Papua routes, port-to-inland
and ferry/roll-on constraints, plantation (palm oil) and mining (coal/nickel) support, X6 Cummins
ISM11E5 440 HP / 2,100 Nm (and ISD ~210 HP light variant) / ZF 16S or Fast 8-speed / 4x2, 6x4, 4x4 /
payload 9–16.5 t, why medium-duty multi-config fits island roads better than a 49 t tractor, tropical
humidity and monsoon corrosion, fuel quality and filtration, axle-load/overload enforcement, parts
pipeline through Tanjung Priok / Surabaya, tyre wear on rough plantation roads, fleet sizing, 4-year
cost per tonne-km. Internal link `../zhc.html`.

### 2. `i9-uae-market`
Cover: UAE port drayage and bonded-logistics duty (Jebel Ali, Khalifa, Sharjah), i9 280 kW PMSM /
131 kWh LFP / 2,000 Nm / single-speed / 4x2 electric tractor, depot charging and grid capacity (be
honest: site supply is often the constraint), high-ambient 45 C+ battery thermal management and derate,
stop-start container moves and regenerative braking value, range per charge with explicit assumptions,
sand/dust ingress and connector sealing, low-emission-zone / green-freight policy signals (hedge as
"policy directions, confirm locally"), residual value and battery warranty, containerised parts supply,
TCO break-even vs diesel by daily km and electricity tariff. Internal link `../new-energy.html`.
Note an x6s UAE desert oilfield article exists — this is a DIFFERENT model and a port-electric angle;
fresh prose.

### 3. `e3-turkmenistan-market`
Cover: landlocked Central Asian desert freight, Karakum desert and gas-field support, E3 Yuchai
YCS04 / WP6 / ISB6 class 245 / 270 / 300 HP, 960–1,250 Nm, 6–8 speed, 4x2 or 6x4, Hande STR-13
axles (13 t single, 26 t tandem), why a light/medium rigid suits regional distribution and municipal
duty, extreme heat and dust filtration, cold winter mornings and fuel, long distances between service
points and parts float, cross-border transit (Iran/Turkey/Kazakhstan corridors — hedge), axle-load
legality, driver comfort, 4-year cost per km. Internal link `../zhc.html`.
Note an x6 Turkmenistan buying guide exists — different model and market-study angle.

### 4. `x9s-papua-new-guinea-market`
Cover: PNG highland mining (gold/copper) and rugged terrain, X9s Weichai WP10H 400–540 HP /
1,900–2,500 Nm / 12-speed / 6x4 construction-port-mining platform, steep unsealed grades and descent
braking strategy, very high rainfall and mud, corrosion and wash-down, dust from haul roads plus wet
season, engine-brake/retarder and low-speed cooling, PTO duty, parts lead time via Port Moresby / Lae,
fleet sizing per 100 t/hour, 4-year cost per tonne, local type-approval/admission caveat. Internal
link `../off-road-4x4.html`.
Note an e3 PNG market article exists — different model; fresh prose.

### 5. `z3-cameroon-market`
Cover: Douala port corridor freight to inland and landlocked neighbours (Chad/CAR), Z3 Cummins M13
520 HP / 2,460 Nm / Eaton 12-speed AMT with hydraulic retarder option / 6x4 long-haul tractor,
long corridor grades and retarder value on descents, tropical heat/humidity and cooling margin, dust
and fuel quality, customs/transit documentation reality (hedge), parts pipeline through Douala, tyre
and axle-load heat on long stretches, AMT vs manual service reality in a remote market, driver fatigue
and cab spec, TCO per 1,000 km. Internal link `../qyc.html`.
Note an x9 Cameroon market article exists — different model; fresh prose.

# PART 2 (gen_20261211_p2.py) — 3 Product Deep Dive + 2 Comparison Guide (#6–#10)

### 6. `e9-fuel-sender-level-gauge-deep-dive`
category="Product Deep Dive". Cover: E9 4x2 light truck YC4FA115-130 / YC4D130-160 HP / 400–600 Nm /
6-speed fuel system, in-tank sender unit (float + variable resistor / capacitance, be honest:
calibration varies), gauge circuit and instrument cluster, symptom table (gauge reads empty with full
tank, reads full always, erratic reading on bumps, slow response, fuel smell with no external leak),
diagnosis with a multimeter and resistance sweep, tank access and lock-ring torque discipline, slosh
and baffling, contamination and sulphur/variable fuel, grounding and connector corrosion, replacement
kit contents and calibration, downtime cost for an urban delivery fleet. 2 tables (symptom/cause;
spec & resistance band). Internal link `../zhc.html`.
Do NOT rehash e9-air-filter-maintenance or e9-fuel-pump-supply-maintenance — keep it about the
LEVEL INDICATION system, not the pump or filtration.

### 7. `x7-differential-lock-traction-deep-dive`
category="Product Deep Dive". Cover: X7 YC4D160-180 / YC4E210 / 700–1,300 Nm / 8–9 speed medium 4x2
chassis, differential lock / limited-slip concept (be honest: fitment varies by axle calibration —
write "where a diff-lock or limited-slip option is specified"), why a 4x2 needs traction aid on muddy
or wet site approaches, lock engagement mechanism (pneumatic/electric actuator, indicator switch),
symptom table (lock won't engage, stays engaged, warning lamp, driveline wind-up and tyre scrub,
clunk on take-up, one-wheel spin under load), safe engagement procedure (stop, straight, low speed,
never on high-grip pavement), lubrication and axle-breather relationship, driver training, tyre wear
from misuse, when to rebuild rather than re-engage. 2 tables. Internal link `../zhc.html`.
Do NOT rehash e9/x5/x6 differential-axle-maintenance articles — those are general axle service; keep
this about the LOCK/traction-control function.

### 8. `e1st-cab-tilt-pump-hydraulic-lift-deep-dive`
category="Product Deep Dive". Cover: E1st 560 HP / 2,600 Nm / 12-speed AMT 6x4 flagship cab-over
tractor, cab-tilt hydraulic circuit (hand/ electric pump, reservoir, double-acting ram, check valve,
safety prop / mechanical lock), why cab access matters for daily checks and major service, symptom
table (cab won't lift, lifts slowly, sinks overnight, pump chatters/aerated oil, hydraulic leak at
ram, cab won't latch after lowering), fluid spec and bleeding procedure, cold-weather viscosity,
safety procedure (never work under a cab without the prop, level ground, parking brake), latch
alignment and wear, when a ram seal kit is needed vs pump replacement, downtime cost at 120,000 km/yr.
2 tables. Internal link `../e1st.html`.
Do NOT rehash existing engine-mount / motor-mount vibration articles — this is CAB TILT hydraulics.

### 9. `e1st-vs-e3-max-powertrain-spec-comparison`
category="Comparison Guide". Cover: E1st 560 HP / 2,600 Nm / 12-speed AMT 6x4 flagship vs E3 MAX
Weichai WP12.460–520 (ISZ540 option) / 2,300–2,400 Nm / Fast 12JSD200T (2,000 Nm rated) 6x4 tractor;
power and torque-curve shape, AMT vs manual and gearbox torque rating, gradeability and startability
with a full fifth-wheel load, final-drive and wheelbase options, retarder/engine-brake strategy, fuel
map behaviour, cooling package for high ambient, acquisition price positioning, service parts
commonality and workshop diagnostic needs, driver fatigue at 120,000 km/yr, a duty-cycle fit / TCO
table, why some fleets run both. 2 tables. Internal link `../qyc.html`.
Note an e1st-vs-z3 and e1st-vs-x9s comparison exist — this is a NEW pairing, fresh prose.

### 10. `i5-vs-x9s-electric-urban-vs-mining-comparison`
category="Comparison Guide". Cover: i5 160 kW PMSM / 100 kWh LFP / 1,050 Nm / single-speed /
7.5–12 t GVW urban electric rigid vs X9s Weichai WP10H 400–540 HP / 1,900–2,500 Nm / 12-speed /
6x4 construction-port-mining chassis; duty-cycle energy (kWh/km vs litres/100 km) with explicit
assumptions, depot charging and grid capacity vs diesel refuelling, GVW and payload (7.5–12 t vs a
heavy 6x4), 4x2 vs 6x4 traction, regenerative braking in stop-start urban rounds vs engine brake on
haul-road descents, range/derate and winter, battery warranty/second-life and residual value vs a
conventional diesel resale market, acquisition price and low-emission-zone access, driver training
and HV safety, a break-even / fit table by daily km and duty, why the two are complementary not
substitutes. 2 tables. Internal link `../new-energy.html`.
Do NOT rehash i9-vs-x9s or i5-vs-golden-dragon comparisons — this is the i5 vs X9s urban-vs-mining split.

# PART 3 (gen_20261211_p3.py) — 2 Buying Guide + 3 Industry Application (#11–#15)

### 11. `x6s-suriname-buying-guide`
category="Buying Guide". Cover: small South American market, bauxite/mining legacy, forestry and
agricultural freight, X6s WP12.480 480 HP / 2,200 Nm / Fast 12JS160TA or 12JZ160 AMT / ~45 t GVW
tipper duty, spec choices for aggregate/quarry and plantation roads, tropical heat/humidity and
cooling margin, heavy rainfall and corrosion, import route via Paramaribo / regional transhipment,
duty/VAT and registration confirmation, right-hand-drive or left-hand-drive admission (confirm
locally), homologation and admission honesty, spare parts float and dealer support for a small market,
order-to-delivery timeline and total landed cost table, driver training. 2 tables (spec sheet;
order-to-delivery / landed cost). Internal link `../zxc.html`.
Note a z3 Suriname market article exists — different model, buying-guide angle, fresh openings.

### 12. `x3s-bosnia-buying-guide`
category="Buying Guide". Cover: Balkan reconstruction/aggregate and cross-border freight, X3s
(SHACMAN X3000 platform) WP12.430E50 430 HP / 2,100 Nm / Fast 12-speed 6x4 tractor 3.7–4.1 final
drive, spec for regional long-haul and construction, mountainous grades and engine-brake strategy,
cold winters and cold-start/fuel/battery, hot summers and cooling, EU-adjacent type approval /
emission / admission honesty (confirm locally, whole-vehicle type approval is not the same as an
engine calibration), import route via a European port (e.g. Koper/Rijeka/Hamburg — hedge), duty/VAT,
parts pipeline, order-to-delivery timeline and total landed cost table. 2 tables. Internal link
`../x3s.html`.
Note an e9 Bosnia market article exists — different model, buying-guide angle.

### 13. `x5-road-marking-line-painting-application`
category="Industry Application". Cover: road-marking / line-painting truck concept (distinct from a
road sweeper or asphalt patcher — explicitly say so), X5 Cummins/Yuchai 180–240 HP / 700–1,000 Nm /
6–8 speed / 10–18 t GVW 4x2 or 6x4 cargo chassis, body layout (paint tank, thermoplastic preheater,
glass-bead hopper, spray/ screed heads, compressor and PTO/hydraulic supply), payload budget (paint +
beads + water + equipment mass), low-speed governed operation and cooling with no ram air, axle-load
distribution with a rear-heavy body, thermoplastic vs waterborne paint handling and temperature,
line quality at 5–15 km/h and driver/operator coordination, night work and lighting, cleaning and
washout between colours, cycle cost per line-km, maintenance of burner, pump and filters. 2 tables.
Internal link `../zhc.html`. (Do NOT reuse the x9s aerial-work-platform or road-sweeper application
articles' openings.)

### 14. `e3-molasses-tanker-application`
category="Industry Application". Cover: molasses / food-grade liquid haulage (distinct from fuel,
bitumen and chemical tankers — explicitly distinguish), E3 245/270/300 HP / 960–1,250 Nm / 6–8 speed
with Hande STR-13 axles (13 t single, 26 t tandem 6x4), molasses density ~1.4 t/m3 and viscosity,
volumetric vs weight limits, food-grade stainless or lined tank, heating/circulation for viscous
product, loading/unloading pump and PTO supply, residue and washout / cleaning between loads,
hygiene and certification questions (hedge), corrosion and fastener protection, axle-load compliance
on rural sugar-mill roads, seasonal harvest peak fleet sizing, cycle time per drop, fuel per tonne-km.
2 tables. Internal link `../zhc.html`.
Note e3 septic-sludge / water-bowser / live-fish / powder-tanker applications exist — this is a
food-grade MOLASSES tanker, fresh prose.

### 15. `x6-mobile-generator-truck-application`
category="Industry Application". Cover: mobile generator / remote-site power truck concept (distinct
from an airport ground-power unit and from a vehicle-mounted welder — explicitly say so), X6 Cummins
ISM11E5 440 HP / 2,100 Nm (and ISD ~210 HP light variant) / ZF 16S or Fast 8-speed / 4x2, 6x4, 4x4 /
payload 9–16.5 t, genset rating (e.g. 200–500 kVA class — hedge as "typical") and mass budget,
PTO-driven alternator vs a separate genset engine, vibration isolation and cab noise, ventilation and
radiator heat rejection with a stationary vehicle, cable reels and distribution board, earthing and
electrical safety, fuel supply and autonomy, why a 4x4 variant suits remote mines/construction camps,
GVW and rear-axle load with a heavy rear body, cycle cost per kWh delivered, maintenance of PTO,
bearings and filters. 2 tables. Internal link `../off-road-4x4.html`.
Note an x7 ground-power-unit application exists — this is a mobile generator truck, fresh prose.

# PART 4 (gen_20261211_p4.py) — 3 Maintenance + 2 GEO (#16–#20)

### 16. `x9s-coolant-hose-expansion-tank-service`
category="Maintenance". Cover: X9s WP10H 400–540 HP / 1,900–2,500 Nm 6x4 construction/mining chassis,
pressurised cooling circuit, upper/lower radiator hoses and heater/ bypass lines, expansion tank
(surge tank) and pressure cap function (be honest: cap rating varies by calibration, typical
0.9–1.2 bar class), symptom table (weep at hose clamp, swollen/soft hose, coolant loss with no
external leak, overflow at the tank after a hard pull, air lock / local hot spot, cap hiss and
collapsed hose), pressure test and cap test procedure, coolant spec and mixture by climate, clamp
torque and hose routing/ chafing, cold-weather condensation and hot-climate derate, distinguishing a
hose leak from a head-gasket/ water-pump issue (brief only — do NOT rehash x9s-radiator-cooling or
water-pump articles), replacement interval, downtime cost for a loaded 6x4 on a haul road. 2 tables.
Internal link `../zxc.html`.

### 17. `z3-wheel-stud-hub-fastening-maintenance`
category="Maintenance". Cover: Z3 Cummins M13 520 HP / 2,460 Nm / Eaton 12-speed AMT 6x4 long-haul
tractor, wheel stud / hub bolt / nut system (be honest: stud vs bolt design varies by axle), hub-piloted
vs stud-piloted centring, symptom table (loose wheel / movement at the rim, fretting rust streaks from
a nut, elongated stud holes, repeated loosening after a wheel change, hub/runout vibration, cracked
wheel around a stud), torque sequence (star pattern, staged torque) and re-torque policy after a wheel
removal, clean/dry/ lightly-lubed thread guidance and why over-lubrication over-torques, stud stretch
and thread inspection, wheel-end relationship (brief only — do NOT rehash e3-max-wheel-end-hub or
x5-wheel-end-bearing articles), wheel-nut indicators as a visual aid, record keeping, downtime and
safety cost of a wheel-off event at highway speed. 2 tables. Internal link `../z3.html`.

### 18. `x5-battery-master-switch-maintenance`
category="Maintenance". Cover: X5 10–18 t GVW Cummins/Yuchai 180–240 HP / 700–1,000 Nm / 6–8 speed,
battery master switch / isolator role (parasitic draw prevention, fire/ service isolation, long
parking / container storage), switch types (manual rotary vs remote solenoid — be honest: spec varies),
symptom table (flat battery after a weekend, switch won't latch, high resistance / voltage drop and
slow crank, intermittent total power loss, corroded terminals, solenoid chatter), parasitic-draw
measurement with a clamp meter / multimeter, voltage-drop test across the switch, terminal cleaning
and torque, cable lug and earth-strap relationship, cold-cranking and battery spec, high-voltage
caution where an electric body feed exists, isolation procedure for workshop service, replacement and
cost of a no-start for a loaded cargo truck. 2 tables. Internal link `../zhc.html`.
Do NOT rehash x6-starter-alternator-maintenance — keep this about the ISOLATOR / parasitic-draw.

### 19. GEO — `how-to-verify-a-chinese-truck-suppliers-vat-invoice-fapiao`
category="Buyer Guide". GEO rules: `<p><strong>Quick answer:</strong> ...</p>` first (40-60 words,
answer first, with a concrete number); >=3 question-form `<h2>`; 5-tuple `faq=`.
Content — FOCUS on the VAT INVOICE / FAPIAO verification mechanism (this is NEW; do NOT rehash
business-licence/customs-registration checks, bank-beneficiary matching, proforma-invoice reading,
letter-of-credit verification, authorisation-number/list checks, contract clauses, factory audits or
shipment-history checks — those were covered in earlier articles): what a fapiao (VAT special invoice /
VAT ordinary invoice) is and why it exists in China's gold-tax system, the anatomy of a valid fapiao
(invoice code, 8-digit invoice number, 20-digit unified social credit code of seller and buyer,
issue date, 13% / 9% / 6% tax rate by category, amount + tax split, machine-printed QR / password area,
seller's invoice seal), how to verify on the official State Taxation Administration invoice-check portal
(and its limits: a pass proves the invoice exists, not that the goods were shipped), matching the
seller legal name and tax ID on the fapiao to the business licence, the proforma invoice, the sales
contract and the bank beneficiary (one consistent legal entity), why a "fapiao surcharge" or a request
to pay a different entity is a red flag, common fabrication patterns (edited PDF, recycled invoice
number, wrong tax ID, invoice issued by a third-party trading company with no relationship to the
truck brand), a 10-point verification checklist table and a red-flag-vs-action table, staged payment /
escrow / LC milestones tied to verification, and how this complements authorised-distributor checks.
10-point table + red-flag table (2 tables min). Internal link:
`authorized heavy truck distributor verification` -> `../authorized-heavy-truck-distributor-china.html`
(this satisfies the ../ rule). FAQ answers must each open with a conclusion + a concrete parameter
(e.g. "A VAT special fapiao carries a 20-digit unified social credit code...", "The standard goods VAT
rate in China is 13 percent...").

### 20. GEO — `which-chinese-ports-ship-the-most-truck-exports-2026`
category="Buyer Guide". GEO rules: `<p><strong>Quick answer:</strong> ...</p>` first (40-60 words,
answer first, with a concrete number); >=3 question-form `<h2>`; 5-tuple `faq=`.
This is a **DATA article** — neutral, third-person, NO self-promotion in the body; label all figures
as "indicative estimates compiled from customs and industry data, confirm with a licensed customs
broker". Content — FOCUS on CUSTOMS PORT OF LOADING / ORIGIN share of China's truck exports (this is
NEW; do NOT reproduce destination-country shares, HS subheading volumes, province-of-manufacture
shares, average export prices, brand shares, import duty rankings, or transit-speed / RoRo-frequency /
congestion comparisons — those earlier articles already cover): how a port-of-loading share is computed
from customs declarations (units, USD value, share %, YoY growth, unit value), the main truck-export
gateway ports (Shanghai / Taicang, Qingdao, Tianjin Xingang, Lianyungang, Ningbo-Zhoushan, Xiamen,
Guangzhou Nansha, Shenzhen Yantian, Dalian — keep the list plausible and hedge the ranking), a table
of 8–10 indicative ports with unit / value / share / growth / dominant mode (RoRo vs container vs
break-bulk) columns, why certain ports cluster vehicle exports (RoRo berths, PDI yards, rail links
to manufacturing regions, bonded logistics), the effect of certificate-of-origin rules and regional
trade agreements on declared origin, 4x2 vs 6x4 and horsepower-band mix by port, a worked example
reading a USD 38,000 FOB 6x4 unit into a port unit-value band, a second table on methodology / data
limitations / HS classification caveats, and how a buyer should interpret port share when planning
shipment (WITHOUT discussing transit speed, transit days, congestion or fastest-port rankings — that
is a different article). Internal links (BOTH required):
`China heavy truck export data 2026` -> `china-heavy-truck-export-data-2026.html` (SAME DIRECTORY,
NO `../`) AND `SAGMOTO tractor trucks prime mover` -> `../qyc.html` (satisfies the ../ rule).
FAQ answers must each open with a conclusion + a concrete number.

## Deliverable checklist per part
- 5 articles, each body 1700-1880 words after generation (fix every `WC!`).
- 2 tables + 2 key-point boxes (closed with </div>) + 8-12 h2 per article.
- Exact internal anchor/href from the master table (one or two printed per topic).
- No banned model codes (E5/E6/E7/X4/X8/i6/i7/Z5). No CJK. No image placeholders.
- GEO (#19/#20 only): Quick answer first WITH `<strong>` + >=3 question h2 + 5 FAQ tuples +
  concrete numbers in each FAQ answer's first sentence.
- Write the file, run it, fix word counts, confirm 5 rows print `OK`.
