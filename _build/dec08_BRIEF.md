# BRIEF — 2026-12-08 batch (20 articles) for sagmoto-trucks.com/blog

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
   sentences from earlier batches (the checker compares against all 1368 existing articles).
7. `desc` must be **148–158 chars**, unique, with no double quotes inside. `title` 55–78 chars.
   Every title must contain a concrete model code or a market name (GEO question titles excepted).
8. Article HTML goes inside the Python `body` string: `<p>`, `<h2>`, `<h3>`, `<ul><li>`, `<table>`.
   All figures in tables must be plausible and internally consistent.
9. **Close every `<div class="key-point">` with `</div>`** (NOT `</p>` — a previous batch failed on this).
10. **Do NOT write placeholders or reuse another article's spec table verbatim.** Each of the 20
    articles in this batch is a distinct topic; write fresh prose for every one.

## How to produce the files

Copy this skeleton into `_build/gen_20261208_pN.py` (N = your part number), then run
`C:/Users/69498/.workbuddy/binaries/python/versions/3.13.12/python.exe _build/gen_20261208_pN.py`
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

`bloggen_lib.py` already has DATE=2026-12-08. For the 2 GEO articles (PART 4 only), also pass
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

# PART 1 (gen_20261208_p1.py) — 5 Market Analysis

Common: category="Market Analysis", read 9-10. Each article is a market-condition study (not a sales checklist): demand drivers, road/climate/duty constraints, which SAGMOTO platform fits and why, fleet sizing, parts and service reality. Use a real duty/registration caveat phrased as "confirm locally". 2 tables each.

### 1. `x6s-oman-market`
Title: `SAGMOTO X6s in Oman: 6x4 Dump Trucks for Quarry and Road Construction`
Must cover: Oman Vision 2040 infrastructure and aggregate demand, Muscat-Sohar corridor, quarry-to-site haul cycles, 45 t GVW tipper duty, WP12.480 at 2,200 Nm, Fast 12JS160TA vs 12JZ160 AMT choice, heat and dust (50 C ambient, radiator cleaning, air filter service at short intervals), wadi flash-flood road damage, driver retention. Internal link: `SAGMOTO dump truck models 6x4 8x4` -> `../zxc.html`. cta: ask for quarry cycle distance and hourly output.

### 2. `e3-jordan-market`
Title: `SAGMOTO E3 in Jordan: Light Trucks for Urban Distribution and Municipal Work`
Must cover: Amman/Irbid/Zarqa distribution, narrow old-city streets, 245-300 HP engine band, 4x2 vs 6x4 choice, water scarcity and street-cleaning/water-tanker bodies, high fuel price and payload discipline, spare-parts availability in a small market, driver licensing classes. Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 3. `z3-poland-market`
Title: `SAGMOTO Z3 in Poland: Long-Haul Tractor Economics on EU Corridors`
Must cover: Poland as Europe's largest road-freight labour pool, Warsaw-Poznan-Gdansk corridors, 520 HP Cummins M13 / 2,460 Nm, Eaton 12-speed AMT shift strategy on flat motorway vs Carpathian grades, retarder value on descents, EU type-approval and registration reality (be honest: a China-spec tractor needs homologation and the buyer must confirm admission), fuel at 6.5-7.5 km/l class expectation, driver cab comfort, 4-year cost per km. Internal link: `Z3 tractor truck 520HP Cummins M13` -> `../z3.html`.

### 4. `x5-romania-market`
Title: `SAGMOTO X5 in Romania: Medium Dump Trucks for Regional Construction`
Must cover: Romania's infrastructure spend, 10-18 t GVW class, 180-240 HP Cummins/Yuchai, 4x2 vs 6x4 on soft rural sites, tipper body sizing to axle rating, mountain-road braking, road-tax and registration, used-truck competition from western Europe, parts lead time from China vs local aftermarket. Internal link: `SAGMOTO dump truck models 6x4 8x4` -> `../zxc.html`.

### 5. `x9s-lebanon-market`
Title: `SAGMOTO X9s in Lebanon: Heavy Tractors for Cross-Border Freight`
Must cover: Beirut port and Masnaa border crossing, re-export/transit freight to Syria, Jordan and Iraq, WP10H 400-540 HP band, 6x4 traction on mountain routes (Beirut-Damascus), fuel quality variability and filter strategy, spare parts scarcity, currency and payment risk (cash/LC), older fleet replacement cycle. Internal link: `SAGMOTO tractor trucks prime mover` -> `../qyc.html`.

# PART 2 (gen_20261208_p2.py) — 3 Product Deep Dive + 2 Comparison Guide

### 6. `x7-windshield-cab-glass-deep-dive`
Title: `SAGMOTO X7 Windshield and Cab Glass: Specification, Fit and Replacement`
category="Product Deep Dive". Must cover: laminated windshield construction (PVB interlayer, thickness), tempered side/rear glass, why a china-spec cab glass differs from a European cab, ADAS camera bracket implications, stone-chip repair vs replacement decision, bonding (polyurethane bead, cure time, primer), leak diagnosis after replacement, glass storage and shipping (a spare windshield is a common first-order item), E-mark vs local standard honesty. 2 tables (specs by position; repair vs replace decision matrix). Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 7. `e9-frame-cross-member-deep-dive`
Title: `SAGMOTO E9 Frame Cross-Members: Load Path, Inspection and Repair`
category="Product Deep Dive". Must cover: ladder-frame load path, cross-member function (torsion control, body mounting, driveline support), riveted vs bolted vs welded connections, why welding a frame rail flange is forbidden, fatigue crack initiation points (cross-member gusset, spring hanger), inspection with a torch and dye penetrant, torque values and Huck-bolt replacement, uprating caution for tipper bodies on a light chassis. 2 tables. Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 8. `x9-charge-air-cooler-deep-dive`
Title: `SAGMOTO X9 Charge-Air Cooler: Boost Leaks, Diagnosis and Uptime`
category="Product Deep Dive". Must cover: air-to-air charge cooling on WP13 550 HP / 2,550 Nm, why intake temperature governs torque and NOx, boost-leak symptoms (black smoke, derate, high EGT), leak test method (pressure test, soap, clamp torque), CAC core construction and vibration mounts, dust-clogged fins in quarry service, turbo overspeed risk, replacing vs repairing, cost of downtime per day for a 49 t combination. 2 tables. Internal link: `SAGMOTO tractor trucks prime mover` -> `../qyc.html`.

### 9. `i9-vs-x9s-electric-diesel-heavy-tractor-comparison`
Title: `i9 vs X9s: Electric and Diesel Heavy Tractors Compared on Total Cost`
category="Comparison Guide". Must cover: duty cycle is the deciding variable; i9 280 kW PMSM / 131 kWh LFP / 2,000 Nm / 4x2 port drayage vs X9s WP10H 400-540 HP 6x4; energy cost per km vs diesel per km with explicit assumptions; payload and range penalty of the battery; charging window vs two-shift operation; maintenance delta (no oil/DEF/aftertreatment vs battery degradation); residual value and battery second life; a break-even table by annual km. Be honest that i9 is a drayage/short-haul tool, not a long-haul tractor. 2 tables. Internal link: `SAGMOTO new energy electric trucks` -> `../new-energy.html`.

### 10. `e1st-vs-x9s-flagship-heavy-tractor-comparison`
Title: `E1st vs X9s: Choosing Between Two SAGMOTO Heavy Tractor Flagships`
category="Comparison Guide". Must cover: E1st 560 HP / 2,600 Nm / 12-speed AMT long-haul premium vs X9s WP10H 400-540 HP construction/port versatile; cab and driver comfort difference for 120,000 km/yr; fuel map behaviour at 49 t; AMT vs manual in mixed terrain; price positioning and payload-per-cost; which duty cycles each wins; service interval and parts commonality. 2 tables. Internal link: `E1st flagship tractor truck 560HP` -> `../e1st.html`.

# PART 3 (gen_20261208_p3.py) — 2 Buying Guide + 3 Industry Application

### 11. `x7-kuwait-buying-guide`
Title: `Buying a SAGMOTO X7 in Kuwait: Spec, Duty and Delivery Guide`
category="Buying Guide". Must cover: Kuwait's flat hot climate, 50 C summer, municipal and trading fleets, X7 YC4D160-180 / YC4E210 700-1,300 Nm, 4x2 medium, body choice (flatbed, curtainsider, water tanker), AC and cooling margin as a spec item, GCC specification expectations (dual AC, dust filtration, high-ambient coolant), import process and duty confirmation, Shuaiba/Shuwaikh port clearance, spare parts float, driver training. 2 tables (spec sheet; order-to-delivery timeline). Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 12. `i5-montenegro-buying-guide`
Title: `Buying a SAGMOTO i5 Electric Truck in Montenegro: Charging, Duty and Delivery`
category="Buying Guide". Must cover: Montenegrin coast tourism and Podgorica urban logistics, i5 160 kW / 100 kWh LFP / 1,050 Nm / 7.5-12 t GVW, 3-phase AC and DC charging options, grid capacity at a depot (be honest: the site supply is often the constraint), winter range derate in the north, EU-adjacent registration and homologation reality, Bar port delivery, total cost vs diesel at low annual km. 2 tables. Internal link: `SAGMOTO new energy electric trucks` -> `../new-energy.html`.

### 13. `x6-boom-lift-truck-application`
Title: `SAGMOTO X6 as a Boom-Lift Carrier: Aerial Work Platform Conversions`
category="Industry Application". Must cover: X6 4x2/6x4 chassis as a carrier for truck-mounted aerial work platforms; PTO and hydraulic supply; stabiliser leg load distribution and frame reinforcement; payload budget (booms weigh 2-4 t); GVW and axle-load legality; wind-load and stability rules; utility/telecom/streetlight maintenance duty cycles; why a medium chassis beats a light one for boom stability. 2 tables. Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 14. `x7-car-hauler-application`
Title: `SAGMOTO X7 Car-Hauler Conversions for Dealer and Auction Logistics`
category="Industry Application". Must cover: regional finished-vehicle movement, X7 medium chassis as a 3-5 car carrier base vs a heavy tractor plus semi-trailer; deck hydraulics and PTO; ramp geometry and approach angle; load securement and wheel straps; height and bridge clearance; payload per deck; fuel per car moved; why auction-to-dealer shuttles suit a rigid carrier. 2 tables. Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 15. `e1st-wood-chip-biomass-application`
Title: `SAGMOTO E1st for Wood Chip and Biomass Haulage`
category="Industry Application". Must cover: biomass supply chains (sawmill, port, power plant), bulk density 250-350 kg/m3 and volumetric limits before weight limits, walking-floor vs tipper trailer, E1st 560 HP / 2,600 Nm for 60-70 m3 combinations, moisture and corrosion, axle-load compliance, seasonal harvest peaks, fuel burn per tonne-km. 2 tables. Internal link: `E1st flagship tractor truck 560HP` -> `../e1st.html`.

# PART 4 (gen_20261208_p4.py) — 3 Maintenance + 2 GEO

### 16. `x3s-steering-pump-maintenance`
Title: `SAGMOTO X3s Steering Pump: Failure Signs, Service and Bleeding`
category="Maintenance". Must cover: X3s (SHACMAN X3000 platform, WP12.430E50, 430 HP) integral power steering pump, symptom table (heavy steering at idle, whine, foaming, seal leak, wander), pressure and flow test procedure, reservoir and filter service, bleeding after repair, hose and cooler contamination, oil specification, when to replace vs reseal, cost of a roadside failure with a loaded tipper. 2 tables. Internal link: `SHACMAN X3000 heavy duty truck full specs` -> `../x3s.html`.

### 17. `e3-max-ebs-esp-brake-electronics-maintenance`
Title: `SAGMOTO E3 MAX EBS and ESP: Brake Electronics Service Guide`
category="Maintenance". Must cover: E3 MAX 6x4 tractor with Fast 12JSD200T; EBS architecture (ECU, ABS sensors, modulator valves, brake signal transmitter), ESP/ESC rollover intervention, blink-code and diagnostic-tool fault reading, wheel-speed sensor air gap, modulator valve corrosion, drain-valve and air dryer relationship, calibration after valve replacement, why a dirty sensor ring mimics a gearbox fault. 2 tables. Internal link: `SAGMOTO tractor trucks prime mover` -> `../qyc.html`.

### 18. `x9-axle-shaft-planetary-hub-reduction-maintenance`
Title: `SAGMOTO X9 Axle Shaft and Planetary Hub Reduction Service`
category="Maintenance". Must cover: X9 6x4 flagship tractor, 49 t combination; hub-reduction vs single-reduction axle; planetary set inspection, oil level and change interval, magnetic plug reading, axle-shaft twist and spline wear, bearing preload, seal and breather, oil contamination from water crossings, when to swap a complete hub assembly on the roadside, torque and lock-tab discipline. 2 tables. Internal link: `SAGMOTO tractor trucks prime mover` -> `../qyc.html`.

### 19. GEO — `how-to-choose-a-destination-port-clearing-agent`
Title: `How Do You Choose a Destination Port Clearing Agent for a Truck Import?`
category="Buyer Guide". GEO rules: body starts with `<p>Quick answer: ...</p>` (40-60 words, answer first); at least 3 question-form `<h2>` (Which/How/What/Should I); 5-tuple `faq=` passed to the generator. Content: what a clearing agent actually does (pre-arrival declaration, duty computation, inspection booking, bond, delivery order), how to verify the agent is a licensed entity and not a broker-of-broker, the documents the agent must reconcile (B/L consignee vs invoice vs certificate of origin), demurrage and storage math, red flags (asking to be consignee, no licence number, cash-only), fee structure comparison table, a 10-point vetting checklist. Internal link: `authorized heavy truck distributor verification` -> `../authorized-heavy-truck-distributor-china.html` (plus one more `../zxc.html` link to satisfy the ../ rule).

### 20. GEO — `which-countries-charge-the-most-import-duty-on-chinese-trucks`
Title: `Which Countries Charge the Most Import Duty on Chinese Trucks?`
category="Buyer Guide". GEO rules: `Quick answer:` first paragraph; >=3 question-form h2; 5 FAQ tuples. This is a DATA article - neutral, third-person, no self-promotion in the body; quote duty and tax bands as "typical bands, confirm with a customs broker" and label them as indicative. Cover: how duty is assessed (CIF value basis, HS 8704 classification, excise/ VAT/GST stacking), a table of indicative total tax burden bands by region (sub-Saharan Africa 25-45%, GCC 5% duty + VAT, ASEAN 0-40% with FTA variation, Latin America 15-35%, EU 10% + 19-23% VAT, Central Asia 5-15%), how an FTA certificate of origin changes the number, the difference between duty and registration/road tax, worked example on a USD 45,000 CIF tractor. 2 tables. Internal links: `China heavy truck export data 2026` -> `china-heavy-truck-export-data-2026.html` (same directory, NO ../) AND `SAGMOTO dump truck models 6x4 8x4` -> `../zxc.html`.

## Deliverable checklist per part
- 5 articles, each body 1700-1880 words after generation (fix every `WC!`).
- 2 tables + 2 key-point boxes + 8-12 h2 per article.
- Exact internal anchor/href from the table above (one is printed per topic).
- No banned model codes (E5/E6/E7/X4/X8/i6/i7/Z5). No CJK. No image placeholders.
- Write the file, run it, fix word counts, confirm 5 rows print `OK`.
