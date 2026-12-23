# BRIEF — 2026-12-14 batch (20 articles) for sagmoto-trucks.com/blog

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
   batch against all 1449 existing articles. Write each article from scratch; never reuse a boilerplate
   paragraph or a paragraph-opening sentence from a same-type article (same model different market
   Market Analyses / Buying Guides are the classic trap). Every one of your 5 articles needs a
   distinct opening sentence, and don't reuse table-intro sentences either.
7. **`desc` must be 148–158 chars**, unique, with no double quotes inside. **`title` 55–78 chars.**
   Use the EXACT titles listed in the master table below (they are pre-verified for length/uniqueness).
   Every title must contain a concrete model code or a market name (GEO question titles excepted).
   `keywords` = 5–7 comma-separated ASCII terms, must include a SAGMOTO model name.
8. Article HTML goes inside the Python `body` string: `<p>`, `<h2>`, `<h3>`, `<ul><li>`, `<table>`.
   All figures in tables must be plausible and internally consistent.
9. **Do NOT write placeholders or reuse another article's spec table verbatim.** Each of the 20
   articles in this batch is a distinct topic; write fresh prose for every one.
10. **Avoid near-neighbour topic overlap with existing site articles.** Specific guards for this batch:
    - #6 hub cap: focus on hub-cap lubrication, oil seal and grease fill; do NOT write a general
      "wheel end / hub bearing" article (existing: e3-max-wheel-end-hub-maintenance, x5-wheel-end-bearing-maintenance).
    - #7 gear pump: focus on the gear-type pump itself (rotor, relief valve, cavitation, seal); do NOT
      write a generic "power steering system maintenance" or "PTO/hydraulic pump" article.
    - #8 AdBlue/SCR doser: focus on the tank, level/temperature sensor, dosing module and crystallization;
      do NOT write a "urea pump" or "NOx sensor closed loop" article (existing e3-urea-pump-scr-maintenance,
      x9-nox-sensor-scr-closed-loop-deep-dive).
    - #13 drill-rig transport: focus on hauling/carrying a rig as cargo on an E1st tractor; do NOT write
      a "water well drilling rig chassis" or rig-mounting conversion article (existing x3s-water-well-drilling-rig-chassis-application).
    - #14 silo haulage: focus on demountable silo / bulk solids bin carriers; do NOT write a cement
      bulk tanker or pneumatic-discharge article (existing x6-cement-bulk-tanker-application).
    - #15 veterinary clinic: focus on the mobile clinic body, equipment power, hygiene and animal handling;
      do NOT write a "mobile workshop" or livestock-transport article (existing x7-mobile-workshop-application,
      6 livestock-transport articles).
    - #16 V-rod/torque arm: distinct from the torque-rod-bushing deep dive (x6); focus on V-rod geometry,
      bushings and axle location.
    - #17 fan belt/serpentine: distinct from z3-belt-tensioner-accessory-drive; focus on belt routing,
      rib wear, tension and replacement.
    - #18 radiator cap: distinct from x9s-coolant-hose-expansion-tank-service; focus on the pressure cap,
      boiling point elevation and pressure test.
    - #1 algeria: do NOT re-frame as Maghreb/morocco market analysis; #2 uzbekistan: do NOT re-frame as
      a generic central-asia selection guide; #12 montserrat: island logistics, not a generic Caribbean guide.

## How to produce the files

Copy this skeleton into `_build/gen_20261214_pN.py` (N = your part number), then run
`C:/Users/69498/.workbuddy/binaries/python/versions/3.13.12/python.exe _build/gen_20261214_pN.py`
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

`bloggen_lib.py` already has DATE=2026-12-14. For the 2 GEO articles (PART 4 only, #19 and #20),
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
(same dir, NO ../) AND `SAGMOTO dump truck models 6x4 8x4` -> `../zxc.html` (to satisfy the ../ rule).

## Master table — EXACT slug / title / category / required (anchor, href)

| # | slug | title | category | required internal link (anchor -> href) |
|---|---|---|---|---|
| 1 | x6s-algeria-market | SAGMOTO X6s in Algeria: 480 HP Tippers for Saharan Haul Roads | Market Analysis | SAGMOTO dump truck models 6x4 8x4 -> ../zxc.html |
| 2 | z3-uzbekistan-market | SAGMOTO Z3 in Uzbekistan: 520 HP Tractors for Central Asian Freight | Market Analysis | Z3 tractor truck 520HP Cummins M13 -> ../z3.html |
| 3 | e9-vietnam-market | SAGMOTO E9 in Vietnam: Light Trucks for Mekong Delta Distribution | Market Analysis | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 4 | x5-pakistan-market | SAGMOTO X5 in Pakistan: Medium-Duty Trucks for CPEC Corridors | Market Analysis | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 5 | i9-bahrain-market | SAGMOTO i9 in Bahrain: Electric Tractors for Gulf Port Drayage | Market Analysis | SAGMOTO new energy electric trucks -> ../new-energy.html |
| 6 | x3s-hub-cap-lubrication-seal-deep-dive | SAGMOTO X3s Hub Cap Lubrication and Seal: A Service Deep Dive | Product Deep Dive | SHACMAN X3000 heavy duty truck full specs -> ../x3s.html |
| 7 | e3-gear-pump-power-steering-deep-dive | SAGMOTO E3 Gear Pump and Power Steering: A Service Deep Dive | Product Deep Dive | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 8 | x6s-adblue-tank-scr-doser-deep-dive | SAGMOTO X6s AdBlue Tank and SCR Doser: A Service Deep Dive | Product Deep Dive | SAGMOTO dump truck models 6x4 8x4 -> ../zxc.html |
| 9 | x7-vs-x9s-payload-duty-class-comparison | X7 vs X9s: Comparing SAGMOTO Medium and Heavy Duty Classes | Comparison Guide | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 10 | i5-vs-x6s-electric-vs-diesel-tipper-comparison | i5 vs X6s: SAGMOTO Electric Tipper vs Diesel 6x4 Compared | Comparison Guide | SAGMOTO new energy electric trucks -> ../new-energy.html |
| 11 | e3-max-marshall-islands-buying-guide | Buying a SAGMOTO E3 MAX in the Marshall Islands: Spec and Shipping | Buying Guide | SAGMOTO tractor trucks prime mover -> ../qyc.html |
| 12 | x9-montserrat-buying-guide | Buying a SAGMOTO X9 in Montserrat: Spec, Import Duty, Delivery | Buying Guide | SAGMOTO tractor trucks prime mover -> ../qyc.html |
| 13 | e1st-drill-rig-transport-application | SAGMOTO E1st Drill-Rig Transport: Exploration Site Haulage Guide | Industry Application | E1st flagship tractor truck 560HP -> ../e1st.html |
| 14 | x6-silo-bulk-haulage-application | SAGMOTO X6 Silo Haulage Trucks: Bulk Solids Transport Guide | Industry Application | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 15 | x7-veterinary-clinic-application | SAGMOTO X7 Mobile Veterinary Clinic Trucks: Field Service Guide | Industry Application | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 16 | z3-v-rod-torque-arm-suspension-maintenance | SAGMOTO Z3 V-Rod and Torque Arm Suspension: Inspection Guide | Maintenance | Z3 tractor truck 520HP Cummins M13 -> ../z3.html |
| 17 | e3-max-fan-belt-serpentine-drive-maintenance | SAGMOTO E3 MAX Fan Belt and Serpentine Drive: Service Guide | Maintenance | SAGMOTO tractor trucks prime mover -> ../qyc.html |
| 18 | x5-radiator-cap-pressure-maintenance | SAGMOTO X5 Radiator Cap and Cooling Pressure: Service Guide | Maintenance | SAGMOTO cargo truck flatbed box stake -> ../zhc.html |
| 19 | how-to-check-a-chinese-truck-exporters-name-on-the-bill-of-lading | How Do You Check a Chinese Truck Exporter's Name on the Bill of Lading? | Buyer Guide (GEO) | authorized heavy truck distributor verification -> ../authorized-heavy-truck-distributor-china.html |
| 20 | which-hs-codes-are-used-for-china-truck-exports-2026 | Which HS Codes Are Used for China's Truck Exports in 2026? | Buyer Guide (GEO) | China heavy truck export data 2026 -> china-heavy-truck-export-data-2026.html (NO ../) AND SAGMOTO dump truck models 6x4 8x4 -> ../zxc.html |

**PART assignment:** PART 1 = #1–5, PART 2 = #6–10, PART 3 = #11–15, PART 4 = #16–20.
Write ONLY your assigned 5 into `gen_20261214_pN.py`.

## GEO articles — additional hard rules (#19 and #20 ONLY)

- First body paragraph MUST start with `<p><strong>Quick answer:</strong> ...</p>` — 40–60 words,
  direct conclusion first, with at least one concrete number. (The `<strong>` tag is REQUIRED.)
- At least 3 question-form `<h2>` (Which / How / What / Should I / When / Why / Do / Is / Are / Can).
- Pass `faq=` with exactly 5 `(question, answer)` tuples. Each answer's FIRST sentence gives the
  conclusion and includes a concrete parameter (model / HP / tonnage / GVW / HS code / percentage /
  document field). Answers should be 2-3 sentences.
- A FAQPage JSON-LD is auto-added by the generator; do not add it manually.
- #19 is a **supplier-verification article**: focus strictly on the bill of lading — Shipper, Consignee,
  Notify Party, carrier, B/L number, container/seal numbers, and cross-checking the exporter's legal
  name against the contract, commercial invoice and authorization documents. Do NOT write about bank
  beneficiaries/account names, export contract clauses, VAT fapiao, customs registration codes or
  export licenses (those topics already exist on this site). Link naturally to the authorized
  heavy truck distributor verification entity page.
- #20 is a **DATA / classification article**: neutral, third-person, NO self-promotion in the body.
  Label all figures as "indicative estimates compiled from customs and industry data, confirm with a
  licensed customs broker". Explain what each HS subheading covers (870410 dump trucks, 870421/870422/
  870423 goods vehicles, 870190 tractors, 8702 bus chassis, 8708 parts, 8716 trailers, 870460 electric
  trucks) and include at least 2 tables full of data atoms (units, USD value, share %, average unit
  value). Do NOT write a destination-country share ranking, a segment growth-rate ranking, or a
  "what is the average export price" article — those already exist. Do NOT write about export licenses
  or destination import duty. A short classification-error / declaration-tips section is welcome.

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
