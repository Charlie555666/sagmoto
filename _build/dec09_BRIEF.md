# BRIEF — 2026-12-09 batch (20 articles) for sagmoto-trucks.com/blog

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
   batch. Write each article from scratch; never reuse a boilerplate paragraph. Also avoid reusing
   sentences from earlier batches (the checker compares against all 1388 existing articles).
7. `desc` must be **148–158 chars**, unique, with no double quotes inside. `title` 55–78 chars.
   Every title must contain a concrete model code or a market name (GEO question titles excepted).
8. Article HTML goes inside the Python `body` string: `<p>`, `<h2>`, `<h3>`, `<ul><li>`, `<table>`.
   All figures in tables must be plausible and internally consistent.
9. **Do NOT write placeholders or reuse another article's spec table verbatim.** Each of the 20
   articles in this batch is a distinct topic; write fresh prose for every one.

## How to produce the files

Copy this skeleton into `_build/gen_20261209_pN.py` (N = your part number), then run
`C:/Users/69498/.workbuddy/binaries/python/versions/3.13.12/python.exe _build/gen_20261209_pN.py`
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

`bloggen_lib.py` already has DATE=2026-12-09. For the 2 GEO articles (PART 4 only), also pass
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

# PART 1 (gen_20261209_p1.py) — 5 Market Analysis

Common: category="Market Analysis", read 9-10. Each article is a market-condition study (not a sales
checklist): demand drivers, road/climate/duty constraints, which SAGMOTO platform fits and why, fleet
sizing, parts and service reality. Use a real duty/registration caveat phrased as "confirm locally".
2 tables each. Suggested titles may be adjusted but MUST keep a model code + market name.

### 1. `e3-iraq-market`
Title: `SAGMOTO E3 in Iraq: Light Trucks for Urban Distribution and Reconstruction`
Must cover: post-reconstruction demand in Baghdad/Basra/Erbil, urban distribution and municipal work,
245/270/300 HP engine band, 4x2 vs 6x4 on congested streets, Hande STR-13 axles (13 t / 26 t tandem),
50 C summer heat and dust (radiator, air-filter service at short intervals), fuel-quality variability
and filter strategy, water-tanker / flatbed / box bodies, parts pipeline via Umm Qasr, driver licensing
classes, small-fleet economics. Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.
cta: ask for route length, payload and body type.

### 2. `x6s-yemen-market`
Title: `SAGMOTO X6s in Yemen: 6x4 Dump Trucks for Reconstruction Haulage`
Must cover: reconstruction aggregate and cement haul cycles, port-to-site corridors (Aden / Hodeidah),
45 t GVW tipper duty, WP12.480 at 2,200 Nm, Fast 12JS160TA vs 12JZ160 AMT choice, mountain grades and
wadi flash-flood road damage, heat/dust radiator and filter intervals, fuel quality, parts availability
in a constrained import market, tyre and suspension wear on rough roads, fleet sizing per 100 t/hour.
Internal link: `SAGMOTO dump truck models 6x4 8x4` -> `../zxc.html`. cta: quarry cycle distance + hourly output.

### 3. `x9s-uzbekistan-market`
Title: `SAGMOTO X9s in Uzbekistan: Heavy Trucks for Infrastructure and Transit Freight`
Must cover: landlocked double-landlocked transit corridors, China–Central Asia road freight and TIR,
infrastructure/aggregate demand, X9s WP10H 400–540 HP band / 1,900–2,500 Nm, 6x4 for construction and
port-style yard duty, continental climate (-20 C winter to +40 C summer) and cold-start/fuel issues,
long gradient braking, parts lead time from China, currency/payment (LC) reality, driver comfort on
long shifts, 4-year cost per km. Internal link: `SAGMOTO tractor trucks prime mover` -> `../qyc.html`.
Be honest that China-spec tractors need local type-approval/homologation; buyer must confirm admission.

### 4. `e9-malta-market`
Title: `SAGMOTO E9 in Malta: Light Trucks for Island Urban Delivery Fleets`
Must cover: dense island logistics, Valletta / Marsaxlokk port and freeport, narrow historic streets and
height/weight limits, E9 4x2 light truck YC4FA115-130 / YC4D130-160 HP, 400–600 Nm, 6-speed, front disc
brakes, urban delivery and municipal bodies, short-trip stop-start duty cycle, high fuel price and payload
discipline, salt-air corrosion, EU-adjacent registration/homologation honesty, containerised parts supply,
small-fleet TCO. Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 5. `x6-cyprus-market`
Title: `SAGMOTO X6 in Cyprus: 4x4 Medium Trucks for Quarry and Municipal Work`
Must cover: island quarry/aggregate and municipal fleets, Troodos mountain roads, X6 Cummins ISM11E5
440 HP (and ISD ~210 HP light variant), 2,100 Nm / 800–950 Nm, ZF 16S / Fast 8-speed, 4x2 / 6x4 / 4x4
configurations, payload 9–16.5 t, 4x4 traction on wet limestone sites, summer heat and cooling margin,
EU type-approval reality (confirm locally), used-truck competition from western Europe, parts lead time.
Internal link: `SAGMOTO off-road 4x4 mining trucks` -> `../off-road-4x4.html`.

# PART 2 (gen_20261209_p2.py) — 3 Product Deep Dive + 2 Comparison Guide

### 6. `x9-valve-seat-recession-deep-dive`
Title: `SAGMOTO X9 Valve Seat Recession: Causes, Diagnosis and Cylinder Head Repair`
category="Product Deep Dive". Must cover: valve-seat recession mechanism on high-BMEP diesels (WP13
550 HP / 2,550 Nm), seat insert material and interference fit, contribution of high EGT, abrasive dust
and high-sulfur fuel, symptoms (valve-lash closing up, hard hot restart, compression loss, rough idle,
power drop), measurement procedure (lash trend, leak-down, borescope), seat replacement vs cylinder-head
rebuild, machining tolerances and seat concentricity, valve-guide wear relationship, break-in and lash
re-check interval, downtime cost of a 49 t combination. 2 tables (symptom/cause matrix; spec & tolerance).
Internal link: `SAGMOTO tractor trucks prime mover` -> `../qyc.html`.

### 7. `x9s-glow-plug-preheat-system-deep-dive`
Title: `SAGMOTO X9s Glow Plug and Preheat System: Cold-Start Service Guide`
category="Product Deep Dive". Must cover: X9s WP10H cold-start architecture in cold regions, glow plug /
intake-air preheater options (be honest: configuration varies by engine calibration), ECU preheat timing,
relay and bus-bar, symptom table (long crank, white smoke, misfire on one cylinder, no preheat lamp),
 resistance/current draw test per plug, relay/contactor and fuse checks, wiring-harness voltage drop,
replacement torque and anti-seize, winter fuel and block-heater interaction, battery CCA at -20 C, a
preheat-system diagnostic flow table. Internal link: `SAGMOTO dump truck models 6x4 8x4` -> `../zxc.html`.

### 8. `e3-max-air-compressor-deep-dive`
Title: `SAGMOTO E3 MAX Air Compressor: Brake Air Supply, Unloader and Service`
category="Product Deep Dive". Must cover: E3 MAX 6x4 tractor with Fast 12JSD200T, engine-driven
single/twin-cylinder air compressor, governor cut-in/cut-out pressure bands (e.g. 7.2–8.1 bar class),
unloader mechanism, air dryer and regeneration valve relationship (do NOT duplicate the existing
air-dryer maintenance articles — focus on the compressor head), symptom table (slow build-up, oil
carry-over, overheating, knock, continuous unloading), belt/gear drive and coolant/oil feed, head
rebuild vs complete replacement, leak-down test, why oil in the air line signals a worn head, duty
cycle in stop-start construction haulage. 2 tables. Internal link: `SAGMOTO tractor trucks prime mover` -> `../qyc.html`.

### 9. `e3-max-vs-z3-weichai-cummins-tractor-comparison`
Title: `E3 MAX vs Z3: Weichai and Cummins 6x4 Tractors Compared for Fleet Buyers`
category="Comparison Guide". Must cover: E3 MAX Weichai WP12.460–520 / ISZ540 option, 2,300–2,400 Nm,
Fast 12JSD200T manual (2,000 Nm rated) vs Z3 Cummins M13 520 HP / 2,460 Nm with Eaton 12-speed AMT and
hydraulic retarder option; torque-curve shape and gradeability at 49 t, AMT shift strategy and driver
fatigue on 120,000 km/yr, retarder value on long descents, fuel map behaviour, service parts commonality
and dealer network for Weichai vs Cummins in export markets, cab and driver comfort, acquisition price
positioning, which duty cycles each wins (mixed construction/regional haul vs long-haul motorway).
2 tables (spec comparison; duty-cycle fit / TCO). Internal link: `Z3 tractor truck 520HP Cummins M13` -> `../z3.html`.

### 10. `e9-vs-x5-light-vs-medium-cargo-comparison`
Title: `E9 vs X5: Choosing Between SAGMOTO Light and Medium Cargo Trucks`
category="Comparison Guide". Must cover: E9 4x2 light (YC4FA115-130 / YC4D130-160 HP, 400–600 Nm,
6-speed, front disc brakes) vs X5 10–18 t GVW (Cummins/Yuchai 180–240 HP, 700–1,000 Nm, 6–8 speed,
4x2 / 6x4), licensing/GVW thresholds, body length and cubic capacity, urban access vs regional
distribution, payload-per-cost, fuel per tonne-km with explicit assumptions, driver licence classes,
service interval and parts commonality, a break-even table by annual km and average payload, why a
mixed fleet often beats one size. 2 tables. Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

# PART 3 (gen_20261209_p3.py) — 2 Buying Guide + 3 Industry Application

### 11. `i5-liechtenstein-buying-guide`
Title: `Buying a SAGMOTO i5 Electric Truck in Liechtenstein: Charging, Duty and Delivery`
category="Buying Guide". Must cover: small alpine market and cross-border urban logistics, i5 160 kW
PMSM / 100 kWh LFP / 1,050 Nm / 7.5–12 t GVW, 3-phase AC and DC charging options, depot grid capacity
(be honest: site supply is often the constraint), winter range derate and cabin-heating energy,
EU/EEA-adjacent registration and homologation reality (confirm admission), delivery via a North Sea
port plus rail/road, duty and VAT confirmation, total cost vs diesel at low annual km, dealer/parts
support model for a micro-market. 2 tables (spec sheet; order-to-delivery timeline). Internal link:
`SAGMOTO new energy electric trucks` -> `../new-energy.html`.

### 12. `x7-andorra-buying-guide`
Title: `Buying a SAGMOTO X7 in Andorra: Mountain Roads, Spec and Delivery`
category="Buying Guide". Must cover: Pyrenean steep grades and winter, X7 YC4D160-180 / YC4E210
700–1,300 Nm, 8–9 speed, 4x2 medium chassis, body choice (box, flatbed, water tanker), engine brake /
exhaust brake and cooling margin as spec items, tyre and chain provision, GVW and axle-load legality on
mountain passes, import route via Spain/France and customs/duty confirmation, spare parts float, driver
training for grade descent, order-to-delivery timeline. 2 tables. Internal link:
`SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 13. `x6s-demountable-swap-body-application`
Title: `SAGMOTO X6s Demountable Swap-Body Conversions for Construction Logistics`
category="Industry Application". Must cover: demountable / swap-body (BDF-style) concept, X6s 6x4
~45 t GVW chassis as carrier, hydraulic lift legs and twist-lock geometry, body length/height limits,
payload penalty of the swap gear (typically 0.6–1.2 t), axle-load distribution with a rear overhang,
one-chassis / multi-body duty cycle for quarry-to-site and waste streams, drop-and-pick cycle time,
legal dimensions and lighting, maintenance of legs/locks/hydraulics, cost per swap vs a dedicated
tipper. 2 tables. Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 14. `x7-brick-grab-application`
Title: `SAGMOTO X7 Brick-Grab Trucks for Masonry and Block Delivery Fleets`
category="Industry Application". Must cover: masonry block / brick delivery to building sites, X7
medium chassis as a brick-grab (hiab-style crane + grab) base, crane moment and reach chart, stabiliser
leg load distribution and frame reinforcement, payload budget (crane + grab 1.5–2.5 t, blocks 4–7 t),
GVW and axle-load legality, load securement and pallet geometry, cycle time per drop, why a medium rigid
chassis beats a light one for crane stability, operator licensing and PTO/hydraulic supply. 2 tables.
Internal link: `SAGMOTO cargo truck flatbed box stake` -> `../zhc.html`.

### 15. `x5-bulk-fertilizer-application`
Title: `SAGMOTO X5 Bulk Fertilizer Haulage: Body, Payload and Corrosion Control`
category="Industry Application". Must cover: fertilizer supply chain (port/warehouse to farm co-op),
bulk density of urea/DAP/NPK (0.7–1.1 t/m3) and volumetric vs weight limits, X5 10–18 t GVW
180–240 HP, tipper vs walking-floor vs bulk-tanker body choice, moisture caking and washout, corrosion
of steel bodies and fasteners (ammonia/chloride), liners and coatings, axle-load compliance on rural
roads, seasonal peak fleet sizing, fuel burn per tonne-km, cleaning between product grades. 2 tables.
Internal link: `SAGMOTO dump truck models 6x4 8x4` -> `../zxc.html`.

# PART 4 (gen_20261209_p4.py) — 3 Maintenance + 2 GEO

### 16. `x3s-oil-filter-lubrication-maintenance`
Title: `SAGMOTO X3s Oil Filter and Lubrication Service: Intervals and Failure Signs`
category="Maintenance". Must cover: X3s (SHACMAN X3000 platform, WP12.430E50, 430 HP) lubrication
circuit, full-flow and bypass filter roles, bypass-valve behaviour with a clogged element, oil
specification and viscosity grade by climate, service interval by duty (highway vs quarry vs idle-heavy),
symptom table (low hot-idle pressure, dilution, soot thickening, metal in the filter, weeping seal),
filter cut-open inspection, oil sampling/analysis, cold-start bypass and anti-drainback, sump pickup
and oil-pump relationship, disposal and cost of a roadside failure with a loaded tractor. 2 tables.
Internal link: `SHACMAN X3000 heavy duty truck full specs` -> `../x3s.html`.

### 17. `e1st-cylinder-liner-wet-sleeve-maintenance`
Title: `SAGMOTO E1st Wet Cylinder Liners: Cavitation, Coolant and Inspection`
category="Maintenance". Must cover: E1st 560 HP / 2,600 Nm wet-liner (replaceable sleeve) construction,
liner cavitation erosion mechanism (coolant vapour bubbles from liner vibration), coolant chemistry,
supplemental coolant additive (SCA) and nitrite level, symptom table (coolant in oil, external seepage
at the liner seal, blowby, overheating, liner pitting on teardown), liner protrusion and O-ring/seal
condition, block counterbore inspection, honing/glaze and ring seating after a liner swap, torque
sequence discipline, coolant filter and change interval, when a pitted liner must be replaced rather
than reused. 2 tables. Internal link: `E1st flagship tractor truck 560HP` -> `../e1st.html`.

### 18. `i9-ptc-cabin-heater-maintenance`
Title: `SAGMOTO i9 PTC Cabin Heater: Electric Truck HVAC Service and Winter Range`
category="Maintenance". Must cover: i9 280 kW PMSM / 131 kWh LFP / 2,000 Nm 4x2 electric tractor with
no engine waste heat, PTC coolant heater and HVAC architecture, high-voltage interlock and isolation
procedure before ANY service (safety first, be explicit), symptom table (no heat, slow warm-up, fault
code, blower-only, coolant leak), HV fuse/contactor and CAN diagnostic reading, coolant loop bleeding,
energy draw of cabin heat (typically 3–6 kW) and winter range derate, depot pre-heating while plugged
in, seat/wheel heaters as a lower-energy alternative, why a heater fault is a dealer-level HV job.
2 tables. Internal link: `SAGMOTO new energy electric trucks` -> `../new-energy.html`.

### 19. GEO — `how-to-check-a-truck-brands-official-authorized-distributor-list`
Title: `How Do You Check a Truck Brand's Official Authorized Distributor List Before Paying a Deposit?`
category="Buyer Guide". GEO rules: `<p><strong>Quick answer:</strong> ...</p>` first (40-60 words,
answer first, with a concrete number); >=3 question-form `<h2>`; 5-tuple `faq=`.
Content — FOCUS on the OFFICIAL LIST / DIRECTORY mechanism (this is NEW; do NOT rehash document
notarisation/Apostille, bank-beneficiary matching, customs-registration codes, LC verification or
contract clauses — those were covered in earlier articles): what an official authorised distributor
list/directory is, where a brand publishes it (official domain, regional subsidiary, dealer portal),
how to match the listed legal entity name to the proforma invoice and the exporter's business licence,
checking territory, validity period and product scope in the listing, SQIDACN / SAG-style authorisation
reference numbers and how to ask the brand to confirm them in writing, verifying the website domain and
email domain against the brand's official domain, the difference between a listed distributor and a
broker/trading company that merely claims one, red flags (screenshot-only "certificates", free-mail
addresses, a listing that expired), a 10-point verification checklist and a staged-payment escrow/LC
approach tied to verification milestones. Include a table of list/registry fields to reconcile and a
table of red flags vs verification actions. Internal link:
`authorized heavy truck distributor verification` -> `../authorized-heavy-truck-distributor-china.html`
(this satisfies the ../ rule). FAQ answers must each open with a conclusion + a concrete parameter.

### 20. GEO — `which-regions-take-the-largest-share-of-china-dump-truck-exports-2026`
Title: `Which Regions Take the Largest Share of China's Dump Truck Exports in 2026?`
category="Buyer Guide". GEO rules: `<p><strong>Quick answer:</strong> ...</p>` first (40-60 words,
answer first, with a concrete number); >=3 question-form `<h2>`; 5-tuple `faq=`.
This is a **DATA article** — neutral, third-person, NO self-promotion in the body; label all figures
as "indicative estimates compiled from customs and industry data, confirm with a licensed customs
broker". Content — FOCUS on REGION/continent-aggregate share (this is NEW; do NOT reproduce a
country-by-country top-destinations ranking, brand share tables, province-of-origin share or HS
sub-heading growth tables, which earlier articles already cover): how HS 870410 (dump trucks) is
defined and how regional shares are computed (export volume in units, export value in USD, unit value,
share % and YoY growth), a table of 6–7 indicative regional blocs (e.g. Sub-Saharan Africa, Southeast
Asia, Middle East / GCC, Central Asia, Latin America, South Asia, Other) with unit/value/share/growth
columns, why regional aggregates differ from single-country destination lists, the effect of Belt and
Road corridor projects and regional FTA/certificate-of-origin rules, 6x4 vs 8x4 mix by region, and a
worked example reading a USD 45,000 CIF 6x4 unit into a regional unit-value band. Include a second
table on methodology / data limitations. Internal links (BOTH required):
`China heavy truck export data 2026` -> `china-heavy-truck-export-data-2026.html` (SAME DIRECTORY,
NO `../`) AND `SAGMOTO dump truck models 6x4 8x4` -> `../zxc.html` (satisfies the ../ rule).
FAQ answers must each open with a conclusion + a concrete number.

## Deliverable checklist per part
- 5 articles, each body 1700-1880 words after generation (fix every `WC!`).
- 2 tables + 2 key-point boxes (closed with </div>) + 8-12 h2 per article.
- Exact internal anchor/href from the table above (one is printed per topic).
- No banned model codes (E5/E6/E7/X4/X8/i6/i7/Z5). No CJK. No image placeholders.
- GEO (PART 4 #19/#20 only): Quick answer first + >=3 question h2 + 5 FAQ tuples + concrete
  numbers in each FAQ answer.
- Write the file, run it, fix word counts, confirm 5 rows print `OK`.
