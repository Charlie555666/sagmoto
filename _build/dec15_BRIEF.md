# BRIEF — 2026-12-15 batch (20 articles) for sagmoto-trucks.com/blog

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
   batch against all 1469 existing articles. Write each article from scratch; never reuse a boilerplate
   paragraph or a paragraph-opening sentence from a same-type article (same model different market
   Market Analyses / Buying Guides are the classic trap). Every one of your 5 articles needs a
   distinct opening sentence, and don't reuse table-intro sentences either.
7. **`desc` MUST be 148–158 chars** (put this FIRST when drafting each article), unique, with no
   double quotes inside. **`title` 55–78 chars.** Use the EXACT titles listed in the master table
   below (they are pre-verified for length/uniqueness). Every title must contain a concrete model
   code or a market name (GEO question titles excepted). `keywords` = 5–7 comma-separated ASCII
   terms, must include a SAGMOTO model name.
8. Article HTML goes inside the Python `body` string: `<p>`, `<h2>`, `<h3>`, `<ul><li>`, `<table>`.
   All figures in tables must be plausible and internally consistent.
9. **Do NOT write placeholders or reuse another article's spec table verbatim.** Each of the 20
   articles in this batch is a distinct topic; write fresh prose for every one.
10. **Avoid near-neighbour topic overlap with existing site articles.** Specific guards for this batch:
    - #6 X9 brake caliper: focus on the caliper body, stiffness, pad hardware, torque and disc
      compatibility on a 550 HP 6x4 tractor. Do NOT write a brake-pad/disc *maintenance* procedure
      (existing e9-brake-disc-caliper-maintenance) and do NOT write drum-brake lining content.
    - #7 E1st drawbar/tow hitch: focus on the rear drawbar, pintle/tow-eye coupling, rated towed
      mass, mounting and frame reinforcement. Do NOT write fifth-wheel / kingpin / saddle maintenance
      (existing e3-max-fifth-wheel-maintenance, e1st-kingpin-maintenance).
    - #8 E3 power take-off: focus on the PTO unit itself — gearbox aperture, ratio, output torque,
      flange standards, engagement sequence and duty cycle. Do NOT write a PTO *maintenance* article
      or a hydraulic pump article (existing x6s-pto-maintenance, x7-pto-hydraulic-pump-maintenance).
    - #13 bin lifter: focus on the bin-lift mechanism — grab arms, guide rails, hydraulic clamping,
      compatibility with 120/240/660/1100 L standard bins, cycle time. Do NOT write a refuse
      compactor body / packing / ejection article (5 garbage-compactor articles already exist).
    - #14 asphalt distributor: focus on binder spraying — tank heating, spray bar, nozzle spacing,
      application rate in L/m2 and calibration. Do NOT write asphalt *transport/tanker*, patcher,
      chip spreader or road-marking articles (existing x9-bitumen-asphalt-transport-application,
      z3-bitumen-transport-application, e3-max-asphalt-patcher-application,
      x5-road-marking-line-painting-application).
    - #15 outside broadcast: focus on the mobile uplink / OB van body — satellite antenna,
      generator power, rack cooling, cable drums and stabilisers. Do NOT write a mobile-stage,
      event-truck or mobile-showroom article (existing e3-max-mobile-stage-application).
    - #16 weatherstrip: focus on all cab glass and door-frame weatherstrips — EPDM ageing, wind
      noise, water ingress tests and resealing. Do NOT write door lock/hinge or a general door-seal
      article (existing e3-max-door-seal-cab-maintenance).
    - #17 DEF tank level sensor: focus on the level/temperature sensor, float or ultrasonic
      principle, crystallisation around the sensor, tank cleaning and fault codes. Do NOT write SCR
      dosing, NOx closed-loop, urea pump or AdBlue tank/doser articles (existing
      x6s-adblue-tank-scr-doser-deep-dive, e3-urea-pump-scr-maintenance,
      x9-nox-sensor-scr-closed-loop-deep-dive).
    - #18 shackle/spring pin: focus on shackle plates, spring pins, bushings and pin-to-bushing
      clearance measurement on a tandem bogie. Do NOT write leaf-spring blade replacement,
      trunnion/balance-shaft suspension or wheel-end content (existing x3s-leaf-spring-suspension-
      maintenance, x7-leaf-spring-maintenance, x3s-trunnion-tandem-suspension-maintenance).
    - #1 San Marino / #2 Bonaire / #3 Saint Martin / #4 Virgin Islands: island logistics only —
      port-to-warehouse legs, steep grades, salt air, spare-parts lead time, small fleet sizes.
      Do NOT re-frame as a generic Caribbean/Europe regional guide.
    - #9 and #10 comparisons: write a genuine spec-by-spec decision guide; do NOT reuse the
      opening or table-intro sentences of any existing `-vs-` article.
    - #11 Egypt / #12 Oman buying guides: keep to import procedure, duty/VAT structure, spec
      selection and delivery for THAT country; do NOT re-frame as a regional market analysis.

## How to produce the files

Write `_build/gen_20261215_pN.py` (N = your part number), then run
`C:/Users/69498/.workbuddy/binaries/python/versions/3.13.12/python.exe _build/gen_20261215_pN.py`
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

`bloggen_lib.py` already has DATE=2026-12-15. For the 2 GEO articles (PART 4 only, #19 and #20),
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
GEO #20 (data article) needs BOTH: `China heavy truck export data 2026` ->
`china-heavy-truck-export-data-2026.html` (same dir, NO ../) AND
`SAGMOTO tractor trucks prime mover` -> `../qyc.html` (to satisfy the ../ rule).

## Master table — EXACT slug / title / category / required (anchor, href)

| # | slug | title | category | required internal link (anchor -> href) |
|---|---|---|---|---|
| 1 | i5-san-marino-market | SAGMOTO i5 in San Marino: Electric Light Trucks for Urban Delivery | Market Analysis | SAGMOTO new energy electric trucks -> ../new-energy.html |
| 2 | e9-bonaire-market | SAGMOTO E9 in Bonaire: Light Trucks for Island Supply Chains | Market Analysis | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 3 | x6-st-martin-market | SAGMOTO X6 in Saint Martin: Medium Trucks for Island Freight | Market Analysis | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 4 | x5-virgin-islands-market | SAGMOTO X5 in the Virgin Islands: Port Distribution Trucks | Market Analysis | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 5 | i9-norway-market | SAGMOTO i9 in Norway: 280 kW Electric Tractors for Fjord Ports | Market Analysis | SAGMOTO new energy electric trucks -> ../new-energy.html |
| 6 | x9-brake-caliper-deep-dive | SAGMOTO X9 Brake Caliper and Disc Hardware: A Component Deep Dive | Product Deep Dive | SAGMOTO tractor trucks prime mover -> ../qyc.html |
| 7 | e1st-drawbar-tow-hitch-deep-dive | SAGMOTO E1st Drawbar and Tow Hitch: A Component Deep Dive | Product Deep Dive | E1st flagship tractor truck 560HP -> ../e1st.html |
| 8 | e3-power-take-off-deep-dive | SAGMOTO E3 Power Take-Off and PTO Interfaces: A Deep Dive | Product Deep Dive | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 9 | e9-vs-x6-light-duty-class-comparison | E9 vs X6: Comparing SAGMOTO Light and Medium Duty Classes | Comparison Guide | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 10 | i9-vs-x7-electric-vs-diesel-comparison | i9 vs X7: SAGMOTO Electric Tractor vs Diesel Medium Truck | Comparison Guide | SAGMOTO new energy electric trucks -> ../new-energy.html |
| 11 | x9s-egypt-buying-guide | Buying a SAGMOTO X9s in Egypt: Specs, Import Duty, Delivery | Buying Guide | SAGMOTO dump truck models 6x4 8x4 -> ../zxc.html |
| 12 | z3-oman-buying-guide | Buying a SAGMOTO Z3 in Oman: 520 HP Spec, Shipping, Duty | Buying Guide | Z3 tractor truck 520HP Cummins M13 -> ../z3.html |
| 13 | e3-max-bin-lifter-application | SAGMOTO E3 MAX Bin Lifter Trucks: Municipal Collection Guide | Industry Application | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 14 | x6s-asphalt-distributor-application | SAGMOTO X6s Asphalt Distributor Trucks: Road Spraying Guide | Industry Application | SAGMOTO dump truck models 6x4 8x4 -> ../zxc.html |
| 15 | x3s-outside-broadcast-application | SAGMOTO X3s Outside Broadcast Trucks: Mobile Uplink Guide | Industry Application | SHACMAN X3000 heavy duty truck full specs -> ../x3s.html |
| 16 | x7-weatherstrip-cab-seal-maintenance | SAGMOTO X7 Weatherstrip and Cab Sealing: Inspection Guide | Maintenance | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 17 | e9-def-tank-level-sensor-maintenance | SAGMOTO E9 DEF Tank Level Sensor and Crystallization Service | Maintenance | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 18 | x9s-shackle-spring-pin-maintenance | SAGMOTO X9s Shackle and Spring Pin: Suspension Service Guide | Maintenance | SAGMOTO off-road 4x4 mining trucks -> ../off-road-4x4.html |
| 19 | how-to-verify-a-sagmoto-dealers-parts-and-warranty-authorization | How Do You Verify a SAGMOTO Dealer's Parts and Warranty Authorization? | Buyer Guide (GEO) | authorized heavy truck distributor verification -> ../authorized-heavy-truck-distributor-china.html |
| 20 | how-many-trucks-did-china-export-each-month-in-2026 | How Many Trucks Did China Export Each Month in 2026? A Data Review | Buyer Guide (GEO) | China heavy truck export data 2026 -> china-heavy-truck-export-data-2026.html (NO ../) AND SAGMOTO tractor trucks prime mover -> ../qyc.html |

**PART assignment:** PART 1 = #1–5, PART 2 = #6–10, PART 3 = #11–15, PART 4 = #16–20.
Write ONLY your assigned 5 into `gen_20261215_pN.py`.

## GEO articles — additional hard rules (#19 and #20 ONLY)

- First body paragraph MUST start with `<p><strong>Quick answer:</strong> ...</p>` — 40–60 words,
  direct conclusion first, with at least one concrete number. (The `<strong>` tag is REQUIRED.)
- At least 3 question-form `<h2>` (Which / How / What / Should I / When / Why / Do / Is / Are / Can).
- Pass `faq=` with exactly 5 `(question, answer)` tuples. **Each answer's FIRST sentence gives the
  conclusion AND includes a concrete parameter (model / HP / tonnage / kW / kWh / percentage /
  HS code / number of documents / days).** Answers should be 2-3 sentences. A script checks every
  FAQ answer for a digit in the first sentence — do not fail this.
- A FAQPage JSON-LD is auto-added by the generator; do not add it manually.
- #19 is a **supplier/authorisation-verification article**: focus strictly on the *scope* of a
  dealer's parts-and-warranty authorisation — genuine parts catalogue access, part-number
  traceability, warranty job-card acceptance, claim submission rights, territorial limits and what
  documents prove each. Do NOT write about verifying the authorisation *certificate's authenticity*,
  SQIDACN/SAG authorisation numbers, official distributor lists, VAT fapiao, bills of lading, bank
  beneficiaries or export licences (those all already exist on this site). Link naturally to the
  authorized heavy truck distributor verification entity page.
- #20 is a **DATA / time-series article**: neutral, third-person, NO self-promotion in the body.
  Label all figures as "indicative estimates compiled from customs and industry data, confirm with a
  licensed customs broker". Present a month-by-month 2026 table (units, USD value, average unit
  value, month-on-month and year-on-year change) plus a second table of quarterly aggregates or
  segment splits, full of data atoms. Explain seasonal drivers (Spring Festival shutdown, Q4
  shipment push, port congestion) without inventing official statistics. **Do NOT write** a
  destination-country ranking, a provincial share ranking, a loading-port share ranking, an HS
  subheading classification map, an average-export-price article, or a segment growth-rate ranking —
  those all already exist. Do NOT write about export licences or destination import duty. A short
  "how buyers should read monthly data" section is welcome.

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
| Z3 | Cummins M13, 520 HP | 2,400 Nm | 12-speed AMT | 6x4 tractor, long-haul |
| X5 | Yuchai / Weichai 160–220 HP class | 700–1,000 Nm | 6–8 speed | 4x2 medium/light, 7–12 t payload |
| i5 | 120–160 kW PMSM, 80–140 kWh LFP | ~1,100 Nm | single-speed | 4x2 electric light truck, urban |

## Footer / CTA / company facts (already in the template — do not restate incorrectly)

Company: Shaanxi Fenghan Trading Co., Ltd. | WhatsApp: +86 15319431311 | Email: sales@fenghan-trade.com
The generator auto-adds the header, footer ("Our Network" links to fenghan-trade.com and
dongfengevtrucks.com), the WhatsApp CTA (`wa.me/8615319431311`), canonical, geo meta, Article JSON-LD.
Your `cta_head` and `cta_text` fields fill the CTA box; keep them short and specific to the article.
