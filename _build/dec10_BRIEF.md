# BRIEF — 2026-12-10 batch (20 articles) for sagmoto-trucks.com/blog

You are writing **5 English B2B articles** for a Chinese heavy-truck exporter's blog (SAGMOTO brand).
Audience: overseas fleet owners, dealers, importers. Tone: technical, specific, commercially useful.
No hype, no "in today's fast-paced world", no "as we wrote before". Push SAGMOTO as the brand throughout
(except the one DATA-style GEO article, which must stay neutral/third-person).

## Hard rules

1. **Model whitelist — only these 14:** X3s, E3, E3 MAX, X6, X6s, X7, X9, X9s, E9, i9, E1st, Z3, X5, i5.
   **NEVER** write E5, E6, E7, X4, X8, i6, i7, Z5 or any other model code. Comparisons may only be
   whitelisted-model vs whitelisted-model, or vs a *real* competitor (Yutong, SHACMAN X3000, FAW,
   HOWO, Scania, Volvo, DAF, MAN, Mercedes, Isuzu, Hino, Foton, Kamaz, Tatra, JAC, etc.). A banned
   model anywhere in the file fails the whole batch. "SHACMAN X3000" is a REAL legacy platform (the
   basis of the X3s page) and is allowed only as a comparison baseline — never as a SAGMOTO model.
2. **Length: 1700–1880 words** in the `body` string (target ~1770). The generator prints word counts —
   if it prints `WC!`, adjust and regenerate. Body must be >=1500 words after tag-stripping.
3. **Every article needs:** >=2 `<table>` (each with a `<tr><th>` header row), >=2
   `<div class="key-point">...</div>` boxes, 8–12 `<h2>` sections, and 1–2 internal keyword links
   (exact anchor text from the table below) inside ordinary paragraphs. **Close every key-point
   `<div>` with `</div>` — NOT `</p>`.**
4. **No CJK characters anywhere. No non-ASCII in slug/title/desc** (use straight ASCII apostrophes and
   hyphens only). No image placeholders, no "TODO". Hedge market stats with "industry estimates",
   "typical", "in most export markets" — never present an invented figure as an official statistic.
5. **Don't claim certifications or emissions compliance the trucks don't have.** Say "engine options
   that can be calibrated to the emission standard your market requires" instead.
6. **No duplicated sentences across articles** — a site-wide dup-sentence check runs and fails the
   batch against all 1409 existing articles. Write each article from scratch; never reuse a boilerplate
   paragraph or a paragraph-opening sentence from a same-type article (same model different market
   Buying Guides and Market Analyses are the classic trap). Every one of your 5 articles needs a
   distinct opening sentence.
7. `desc` must be **148–158 chars**, unique, with no double quotes inside. `title` 55–78 chars.
   Every title must contain a concrete model code or a market name (GEO question titles excepted).
8. Article HTML goes inside the Python `body` string: `<p>`, `<h2>`, `<h3>`, `<ul><li>`, `<table>`.
   All figures in tables must be plausible and internally consistent.
9. **Do NOT write placeholders or reuse another article's spec table verbatim.** Each of the 20
   articles in this batch is a distinct topic; write fresh prose for every one.

## How to produce the files

Copy this skeleton into `_build/gen_20261210_pN.py` (N = your part number), then run
`C:/Users/69498/.workbuddy/binaries/python/versions/3.13.12/python.exe _build/gen_20261210_pN.py`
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

`bloggen_lib.py` already has DATE=2026-12-10. For the 2 GEO articles (PART 4 only), also pass
`faq=[("question","answer"), ... 5 tuples]` — `build()` will append the
`<h2>Frequently Asked Questions</h2>` block AND the FAQPage JSON-LD automatically.

Do **not** touch `blog/index.html`, `sitemap.xml`, or other articles. Do not run git.
After writing your file, RUN it and fix any `WC!` lines until every article prints `OK`.

## GEO articles — additional hard rules (PART 4, slugs #19 and #20 ONLY)

- First body paragraph MUST start with `<p><strong>Quick answer:</strong> ...</p>` — 40–60 words,
  direct conclusion first, with at least one concrete number.
- At least 3 question-form `<h2>` (Which / How / What / Should I / When / Why / Do / Is / Are / Can).
- Pass `faq=` with exactly 5 `(question, answer)` tuples. Each answer's FIRST sentence gives the
  conclusion and includes a concrete parameter (model / HP / tonnage / GVW / HS code / percentage).
- A FAQPage JSON-LD is auto-added by the generator; do not add it manually.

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

# PART 1 (gen_20261210_p1.py) — 5 Market Analysis

Common: category="Market Analysis", read 9-10. Each article is a market-condition study (not a sales
checklist): demand drivers, road/climate/duty constraints, which SAGMOTO platform fits and why, fleet
sizing, parts and service reality. Use a real duty/registration caveat phrased as "confirm locally".
2 tables each. Titles may be adjusted but MUST keep a model code + market name.
**Do NOT reuse paragraph-opening sentences between your 5 market articles or with older market
articles on the same country (mongolia/algeria/libya/pakistan each already have ONE article on a
different model). Write five genuinely different openings.**

### 1. `x9s-mongolia-market`
Title: `SAGMOTO X9s in Mongolia: 6x4 Trucks for Mining and Cross-Border Haulage`
Must cover: mining (Oyu Tolgoi class copper/gold, Tavan Tolgoi coal) and China–Mongolia border
crossings (Gashuunsukhait / Zamyn-Uud), X9s WP10H 400–540 HP band / 1,900–2,500 Nm, 6x4 construction
and off-highway haul duty, extreme continental cold (-40 C winter) and cold-start/fuel/battery
strategy, dust and unpaved road abrasion, long idle and PTO duty, parts pipeline via China rail/road
corridors, driver comfort on long remote shifts, fleet sizing per 100 t/hour, 4-year cost per tonne.
Be honest that China-spec trucks need local type-approval/admission; buyer must confirm.
Internal link: `SAGMOTO off-road 4x4 mining trucks` -> `../off-road-4x4.html`. cta: ask for haul
cycle distance, grade and hourly tonnage.

### 2. `x9-algeria-market`
Title: `SAGMOTO X9 in Algeria: 550 HP Tractors for Sahara and Trans-Saharan Freight`
Must cover: north–south Trans-Saharan corridor and Sahara hydrocarbon logistics, X9 Weichai WP13
550 HP / 2,550 Nm / 12-speed or AMT / ~49 t combination, high ambient (45 C+) cooling margin and
radiator/charge-air sizing, long gradeability and engine-brake/retarder strategy on the Hoggar routes,
sand/dust filtration, fuel-quality variability and filtration, tyre/axle-load heat on long desert
stretches, port entry (Algiers/Oran/Annaba), parts float for remote depots, driver fatigue and cab
spec, TCO per 1000 km. 2 tables. Internal link: `SAGMOTO tractor trucks prime mover` -> `../qyc.html`.
Note this market already has an E1st Algeria article — do NOT reuse its sentences; focus on WP13
thermal management and corridor grades.

### 3. `e3-max-libya-market`
Title: `SAGMOTO E3 MAX in Libya: 6x4 Tractors for Reconstruction and Coastal Freight`
Must cover: reconstruction demand and coastal corridor freight (Tripoli–Benghazi–Misrata),
E3 MAX Weichai WP12.460–520 / ISZ540 option, 2,300–2,400 Nm, Fast 12JSD200T (2,000 Nm rated),
6x4 tractor duty, desert heat and dust, fuel quality and filtration, port access and customs reality,
parts availability in a constrained import market, tyre and suspension wear on rough roads, fleet
sizing for aggregate/cement cycles, driver licensing and registration caveats, 4-year cost per km.
2 tables. Internal link: `SAGMOTO tractor trucks prime mover` -> `../qyc.html`.
Note an X3s Libya market article already exists — write fresh prose, no reused openings.

### 4. `x6s-pakistan-market`
Title: `SAGMOTO X6s in Pakistan: 6x4 Dump Trucks for CPEC Infrastructure Haulage`
Must cover: CPEC corridor and infrastructure aggregate/cement haul cycles, X6s WP12.480 480 HP /
2,200 Nm / Fast 12JS160TA vs 12JZ160 AMT, ~45 t GVW tipper duty, mountain grades in the north and
Indus plain heat, monsoon and dust, radiator and filter intervals, fuel quality, axle-load and
overload enforcement reality, parts pipeline via Karachi/Gwadar, tyre wear on rough site roads,
fleet sizing per 100 t/hour, 4-year cost per tonne. 2 tables. Internal link:
`SAGMOTO dump truck models 6x4 8x4` -> `../zxc.html`. cta: quarry cycle distance + hourly output.
Note an X3s Pakistan market article exists — no reused sentences.

### 5. `i5-monaco-market`
Title: `SAGMOTO i5 in Monaco: Electric Trucks for Dense Urban and Port Delivery`
Must cover: micro-state dense urban logistics, Port Hercule and cross-border French supply routes,
narrow streets, height/weight/access limits and low-emission zone pressure, i5 160 kW PMSM / 100 kWh
LFP / 1,050 Nm / 7.5–12 t GVW, depot AC/DC charging and grid capacity (be honest: site supply is
often the constraint), short-trip stop-start duty and regenerative value, salt-air corrosion,
EU/EEA-adjacent registration and homologation honesty (confirm admission), containerised parts
supply, small-fleet TCO vs diesel at low annual km. 2 tables. Internal link:
`SAGMOTO new energy electric trucks` -> `../new-energy.html`.

# PART 2 (gen_20261210_p2.py) — 3 Product Deep Dive + 2 Comparison Guide

### 6. `e9-timing-chain-cam-drive-deep-dive`
Title: `SAGMOTO E9 Timing Chain and Cam Drive: Service, Wear and Noise Diagnosis`
category="Product Deep Dive". Must cover: E9 4x2 light truck YC4FA115-130 / YC4D130-160 HP
400–600 Nm 6-speed, chain (or gear, be honest: calibration varies) cam-drive architecture on a
light four-cylinder diesel, chain vs belt vs gear trade-offs, tensioner and guide rail,
sprocket wear and chain elongation measurement, symptom table (cold-start rattle, high-rpm whine,
timing scatter / hard start, metal in oil, tensioner noise), valve-timing relationship and piston-
to-valve clearance on interference designs, oil quality and change interval as the main wear driver,
inspection via cover removal and dial indicator, replacement kit contents and torque discipline,
downtime cost for an urban delivery fleet. 2 tables (symptom/cause; spec & tolerance).
**Do NOT rehash the existing z3-timing-gear-train or z3-belt-tensioner deep dives — those are
heavy 13-litre platforms; keep this about a light-duty four-cylinder.** Internal link:
`SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 7. `e1st-relay-valve-air-system-deep-dive`
Title: `SAGMOTO E1st Relay Valve and Air Circuit: Brake Response and Troubleshooting`
category="Product Deep Dive". Must cover: E1st 560 HP / 2,600 Nm / 12-speed AMT 6x4 flagship
tractor with a full pneumatic brake circuit, relay valve role (local reservoir dump for fast rear
axle application), treadle/foot valve, quick-release valve, governor cut-in/cut-out (7.2–8.1 bar
class), reservoir and check-valve layout, 4-circuit protection valve, symptom table (slow rear
application, brake drag/release delay, air leak at exhaust port, imbalance, pressure drop on long
grades), leak-down and response-time test procedure with a gauge, line sizing and length effects on
a 49 t combination, trailer coupling and ISO 7638/EBS interface honesty (confirm spec), why a
relay valve is a service item not a repair item, cold-weather moisture and air-dryer relationship
(do NOT duplicate existing air-dryer articles). 2 tables. Internal link:
`E1st flagship tractor truck 560HP` -> `../e1st.html`.

### 8. `x7-tappet-rocker-valve-train-deep-dive`
Title: `SAGMOTO X7 Tappet, Pushrod and Rocker Valve Train: Lash and Wear Guide`
category="Product Deep Dive". Must cover: X7 YC4D160-180 / YC4E210 700–1,300 Nm 8–9 speed medium
4x2 chassis, OHV pushrod valve-train architecture (be honest: configuration varies by engine
calibration), hydraulic vs solid tappet, pushrod straightness, rocker arm and shaft, valve-lash
spec and cold-set procedure, symptom table (tapping at idle, lash drifting closed, power drop,
rough idle, rocker wear / metal in oil), lash trend as a proxy for valve-seat recession (mention
only briefly, do NOT rehash the x9-valve-seat-recession deep dive), oil supply to the top end and
the effect of short-trip stop-start duty, adjustment interval, pushrod/rocker replacement vs head
rebuild, torque discipline after a cab-over engine access job. 2 tables. Internal link:
`SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 9. `x6s-vs-z3-tipper-vs-tractor-comparison`
Title: `X6s vs Z3: Choosing a SAGMOTO Tipper Chassis or Long-Haul Tractor`
category="Comparison Guide". Must cover: X6s WP12.480 / 2,200 Nm / Fast 12JS160TA or 12JZ160 AMT /
~45 t GVW tipper duty vs Z3 Cummins M13 520 HP / 2,460 Nm / Eaton 12-speed AMT with hydraulic
retarder option / 6x4 long-haul tractor; frame and suspension difference (tipper reinforced frame
and short wheelbase vs tractor fifth-wheel and long wheelbase), PTO/hydraulics vs fifth-wheel and
trailer interfaces, torque-curve shape and gradeability, AMT shift strategy and driver fatigue at
120,000 km/yr, retarder value on long descents, fuel map behaviour, tyre and brake wear by duty,
service parts commonality (Weichai vs Cummins dealer networks in export markets), acquisition price
positioning, a duty-cycle fit / TCO table, why some fleets need both. 2 tables. Internal link:
`Z3 tractor truck 520HP Cummins M13` -> `../z3.html`.

### 10. `i9-vs-z3-electric-drayage-vs-diesel-longhaul-comparison`
Title: `i9 vs Z3: SAGMOTO Electric Drayage Tractor vs Diesel Long-Haul Compared`
category="Comparison Guide". Must cover: i9 280 kW PMSM / 131 kWh LFP / 2,000 Nm / single-speed /
4x2 electric tractor for port drayage vs Z3 Cummins M13 520 HP / 2,460 Nm / Eaton 12-speed AMT /
6x4 long-haul tractor with hydraulic retarder; duty-cycle energy (kWh/km vs litres/100 km) with
explicit assumptions, depot charging infrastructure and grid capacity vs diesel refuelling, range
and winter derate, regenerative braking in stop-start port cycles vs retarder on long grades,
payload and axle configuration (4x2 vs 6x4), battery warranty/second-life and residual value,
acquisition price and subsidy/low-emission-zone access, driver training and HV safety, a break-even
table by daily km and energy price, why the two are complementary not substitutes. 2 tables.
Internal link: `SAGMOTO new energy electric trucks` -> `../new-energy.html`.
**Do NOT rehash the existing i9-vs-x9s electric-vs-diesel TCO comparison — keep this about the
AMT Cummins Z3 and the drayage-vs-line-haul split.**

# PART 3 (gen_20261210_p3.py) — 2 Buying Guide + 3 Industry Application

### 11. `e3-max-brunei-buying-guide`
Title: `Buying a SAGMOTO E3 MAX in Brunei: Spec, Duty and Delivery for Oilfield Support`
category="Buying Guide". Must cover: small wealthy market with oil/gas support and limited overland
routes, E3 MAX Weichai WP12.460–520 / ISZ540 option, 2,300–2,400 Nm / Fast 12JSD200T 6x4 tractor,
spec choices for oilfield equipment and heavy plant transport, tropical heat/humidity and cooling
margin, coastal salt-air corrosion protection, right-hand-drive expectation (confirm locally),
import via Muara port, duty/VAT and registration confirmation, homologation and admission honesty,
spare parts float and dealer support for a micro-market, order-to-delivery timeline, driver training.
2 tables (spec sheet; order-to-delivery timeline). Internal link:
`SAGMOTO tractor trucks prime mover` -> `../qyc.html`.
**Note an E9 Brunei market article exists; this is a different model and a buying-guide angle —
write fresh paragraph openings.**

### 12. `x7-anguilla-buying-guide`
Title: `Buying a SAGMOTO X7 in Anguilla: Island Spec, Shipping and Duty Explained`
category="Buying Guide". Must cover: small Caribbean island, tourism/construction supply chains,
X7 YC4D160-180 / YC4E210 700–1,300 Nm / 8–9 speed 4x2 medium chassis, body choice (box, flatbed,
water tanker), tropical salt-air corrosion and underbody protection, hurricane-season resilience and
parts float, narrow island roads and turning circle, GVW and axle-load legality, import route via a
regional transhipment hub and container/ro-ro choice, duty/VAT and registration confirmation,
right-hand-drive or left-hand-drive admission (confirm locally), order-to-delivery timeline and
total landed cost table. 2 tables. Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 13. `e3-powder-tanker-application`
Title: `SAGMOTO E3 Powder Tanker Applications: Bulk Flour, Lime and Plastic Pellets`
category="Industry Application". Must cover: light/medium bulk powder logistics (flour, hydrated
lime, plastic pellets, cement in small lots) distinct from large cement bulk tankers, bulk density
(0.5–1.4 t/m3) and volumetric vs weight limits, E3 245/270/300 HP / 960–1,250 Nm / 6–8 speed with
Hande STR-13 axles (13 t single, 26 t tandem 6x4), pneumatic unloading / blower and PTO supply,
compressor sizing and line pressure, moisture caking and washout, food-grade vs industrial-grade
cleaning between products, corrosion of steel bodies and fasteners, liners and coatings, axle-load
compliance on rural roads, seasonal peak fleet sizing, cycle time per drop, fuel per tonne-km.
2 tables. Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.
**Note an x6-cement-bulk-tanker-application exists — do NOT reproduce a cement bulk tanker article;
keep this about small-lot non-cement powders and the E3's lighter 26 t tandem.**

### 14. `x6-tilt-tray-application`
Title: `SAGMOTO X6 Tilt-Tray Trucks for Recovery and Equipment Transport Fleets`
category="Industry Application". Must cover: tilt-tray / slide-deck recovery truck concept (NOT a
multi-deck car carrier — explicitly distinguish the two), X6 Cummins ISM11E5 440 HP / 2,100 Nm (and
ISD ~210 HP light variant) / ZF 16S or Fast 8-speed / 4x2, 6x4, 4x4 / payload 9–16.5 t, deck
length and tilt angle geometry, winch rating and hydraulic/PTO supply, payload budget (deck + winch
1.5–3 t vs recovered vehicle 6–12 t), GVW and rear overhang axle-load distribution, load securement
and wheel-straps, cycle time per recovery, why a medium rigid chassis suits municipal/rental/plant
fleets, operator licensing and PTO/hydraulic maintenance. 2 tables. Internal link:
`SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 15. `x9s-vacuum-excavator-application`
Title: `SAGMOTO X9s Vacuum Excavator Chassis for Utility and Non-Destructive Digging`
category="Industry Application". Must cover: vacuum/suction excavation for urban utilities and
non-destructive digging (distinct from sewer jetting / vacuum tanker waste work — explicitly say
so), X9s WP10H 400–540 HP / 1,900–2,500 Nm 6x4 chassis, debris tank volume and vacuum blower
drive (PTO or auxiliary engine), high-pressure water lance and tank split, payload budget and
water-weight management, axle-load distribution with a rear-heavy body, PTO/hydraulic supply and
engine rpm governance, suction hose boom reach, noise and urban working-hour constraints, spoil
disposal and washout, GVW/axle-load legality, maintenance of blower, filters and tank seals,
cycle time per excavation and cost per cubic metre. 2 tables. Internal link:
`SAGMOTO dump truck models 6x4 8x4` -> `../zxc.html`.
**Note an x7-vacuum-tanker-sewer-jetting-application exists — do NOT rehash sewer jetting; focus on
dry/suction excavation and spoil handling.**

# PART 4 (gen_20261210_p4.py) — 3 Maintenance + 2 GEO

### 16. `x5-oil-pan-sump-maintenance`
Title: `SAGMOTO X5 Oil Pan and Sump Service: Leaks, Damage and Inspection`
category="Maintenance". Must cover: X5 10–18 t GVW Cummins/Yuchai 180–240 HP / 700–1,000 Nm /
6–8 speed lubrication circuit, stamped-steel vs cast aluminium sump, sump capacity and oil level
checking on level ground, drain plug and thread/torque discipline, gasket/RTV sealing and cure time,
symptom table (weep at the joint, drip after a run, impact crack from road debris, low level with no
external leak, foaming/aeration), pickup tube and O-ring relationship (distinct from the existing
e1st-engine-oil-pump deep dive — focus on the sump not the pump), oil-pan baffling and starve on
gradients, oil specification and viscosity by climate, service interval by duty, underbody shield
inspection on rough rural routes, disposal and cost of a roadside failure with a loaded cargo truck.
2 tables. Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 17. `z3-valve-cover-breather-maintenance`
Title: `SAGMOTO Z3 Valve Cover and Crankcase Breather: Service and Blowby Diagnosis`
category="Maintenance". Must cover: Z3 Cummins M13 520 HP / 2,460 Nm / Eaton 12-speed AMT
6x4 long-haul tractor, valve (rocker) cover gasket and isolator bolts, crankcase ventilation / breather
and oil-separator function (be honest: open vs closed crankcase ventilation varies by emission
calibration), symptom table (oil mist at the cover seam, breather clog and seal weep, excessive
blowby, oil in the charge-air side, rough idle, rising oil consumption), blowby measurement with a
manometer and what the reading means, cover torque sequence and gasket reuse rules,
crankcase pressure and turbocharger seal relationship, cold-weather condensation and short-trip
sludge, filter/separator service interval, when blowby indicates rings or liners rather than a
breather fault (mention only briefly, do not rehash the e1st wet-liner article), downtime cost at
120,000 km/yr. 2 tables. Internal link: `Z3 tractor truck 520HP Cummins M13` -> `../z3.html`.

### 18. `x3s-trunnion-tandem-suspension-maintenance`
Title: `SAGMOTO X3s Trunnion and Tandem Suspension: Wear, Alignment and Service`
category="Maintenance". Must cover: X3s (SHACMAN X3000 platform, WP12.430E50, 430 HP) 6x4 tandem
bogie with trunnion/equalising beam and leaf springs, trunnion bearing and bushing construction,
torque rods / V-rods locating the axles, symptom table (clunk on take-up, uneven tyre wear, dog-
tracking / thrust angle, trunnion shaft play, oil or grease leakage at the trunnion housing,
sagging on one side), trunnion play measurement with a dial indicator, greasing/lubrication interval
and lubricant spec, axle alignment and wheelbase check with a tape/trammel, torque-rod bushing
renewal and torque discipline, u-joint and axle-shaft relationship (brief only), frame and spring
seat inspection, when a worn trunnion must be rebuilt rather than re-greased, downtime cost for a
loaded 6x4 tractor. 2 tables. Internal link:
`SHACMAN X3000 heavy duty truck full specs` -> `../x3s.html`.
**Note an x3s-leaf-spring-suspension-maintenance and an x9s-tandem-bogie-suspension-deep-dive
exist — focus on the TRUNNION SHAFT, equaliser beam and axle-location geometry, not spring leaves
or general bogie theory.**

### 19. GEO — `how-to-verify-a-sagmoto-distributor-authorization-number`
Title: `How Do You Verify a SAGMOTO Distributor Authorization Number Before Paying?`
category="Buyer Guide". GEO rules: `<p><strong>Quick answer:</strong> ...</p>` first (40-60 words,
answer first, with a concrete number); >=3 question-form `<h2>`; 5-tuple `faq=`.
Content — FOCUS on the AUTHORIZATION NUMBER / REFERENCE CODE mechanism (this is NEW; do NOT rehash
official distributor lists/directories, document notarisation/Apostille, bank-beneficiary matching,
customs-registration codes, LC verification, contract clauses or shipment-history checks — those
were covered in earlier articles): what an authorisation reference number (SQIDACN / SAG-style code)
is and where it appears (authorisation letter, brand dealer portal, QR-verifiable certificate),
the anatomy of a typical code (issuer prefix, year, territory code, serial, checksum-like suffix),
how to request written confirmation from the brand's export/channel department with the number,
matching the number to the legal entity on the proforma invoice and the business licence, checking
territory, validity window and product scope attached to the number, checking whether the number
covers trucks only or also parts/warranty, common fabrication patterns (sequential guessable
numbers, a number valid only for a different territory or an expired year, screenshot-only
certificates), QR/short-link verification and domain checks, a 10-point verification checklist table
and a red-flag-vs-action table, staged payment / escrow / LC milestones tied to verification.
Internal link: `authorized heavy truck distributor verification` -> `../authorized-heavy-truck-distributor-china.html`
(this satisfies the ../ rule). FAQ answers must each open with a conclusion + a concrete parameter.

### 20. GEO — `which-countries-import-the-most-china-tractors-hs-870190`
Title: `Which Countries Import the Most Chinese Tractors Under HS 870190 in 2026?`
category="Buyer Guide". GEO rules: `<p><strong>Quick answer:</strong> ...</p>` first (40-60 words,
answer first, with a concrete number); >=3 question-form `<h2>`; 5-tuple `faq=`.
This is a **DATA article** — neutral, third-person, NO self-promotion in the body; label all figures
as "indicative estimates compiled from customs and industry data, confirm with a licensed customs
broker". Content — FOCUS on HS 870190 (other tractors / prime movers, i.e. the residual tractor
heading distinct from 870120 road tractors for semi-trailers and 870410 dump trucks) DESTINATION
COUNTRY shares (this is NEW; do NOT reproduce region/continent aggregates, country rankings for
870410 dump trucks, brand share tables, province-of-origin shares, HS-subheading growth tables,
export price averages, semi-trailer HS 8716 lists, import duty rankings or bus-chassis HS 8702 data,
which earlier articles already cover): how HS 870190 is defined and why the residual heading
captures special/yard/agricultural-derived and non-standard prime movers, how destination shares
are computed (units, USD value, unit value, share %, YoY growth), a table of 8–10 indicative
destination countries/blocs with unit/value/share/growth columns, why these buyers use the residual
heading, the effect of certificate-of-origin rules and regional trade agreements, 4x2 vs 6x4 and
horsepower-band mix by destination, and a worked example reading a USD 38,000 CIF 6x4 unit into
a destination unit-value band. Include a second table on methodology / data limitations and HS
classification caveats. Internal links (BOTH required):
`China heavy truck export data 2026` -> `china-heavy-truck-export-data-2026.html` (SAME DIRECTORY,
NO `../`) AND `SAGMOTO tractor trucks prime mover` -> `../qyc.html` (satisfies the ../ rule).
FAQ answers must each open with a conclusion + a concrete number.

## Deliverable checklist per part
- 5 articles, each body 1700-1880 words after generation (fix every `WC!`).
- 2 tables + 2 key-point boxes (closed with </div>) + 8-12 h2 per article.
- Exact internal anchor/href from the table above (one is printed per topic).
- No banned model codes (E5/E6/E7/X4/X8/i6/i7/Z5). No CJK. No image placeholders.
- GEO (PART 4 #19/#20 only): Quick answer first + >=3 question h2 + 5 FAQ tuples + concrete
  numbers in each FAQ answer.
- Write the file, run it, fix word counts, confirm 5 rows print `OK`.
