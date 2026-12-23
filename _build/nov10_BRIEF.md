# SHARED BRIEF - 2026-11-10 batch (20 articles)

Repo root: `C:\Users\69498\WorkBuddy\20260605101515\sagmoto-repo`
You write ONE file per article: `C:\Users\69498\WorkBuddy\20260605101515\sagmoto-repo\_build\_parts\<slug>.body.html`
For GEO articles ALSO write `<slug>.faq.json` (UTF-8 JSON array of {"q":..., "a":...}, exactly 5 items).

## File format (exact)

```
<!--META
title: <English title, no inner description>
desc: <150-160 characters, unique>
keywords: <comma separated, include SAGMOTO model name>
category: <one of: Market Analysis | Buying Guide | Comparison Guide | Maintenance | Industry Application | Buyer Decision>
read: <7|8|9>
cta_h: <short CTA heading — DIFFERENT wording per article>
cta_p: <one sentence, DIFFERENT wording per article>
-->
<p>...</p>
<h2>...</h2>
...
```

META rules:
- `desc` MUST be 150-160 characters (verify.py enforces 140-165). Count carefully.
- `keywords` must contain the SAGMOTO model name.
- No `:` inside desc or keywords values except the first one separating key/value.
- cta_h / cta_p MUST differ from other articles in this batch in wording.

## Body requirements (verify.py enforces ALL of these)

- **Body word count 1550-1750 words** of visible prose (HTML tags stripped). Aim 1650+. Word counts are MEASURED AFTER STRIPPING TAGS — do NOT trust your own estimate. Agents historically self-report ~150 words too high. WRITE LONG.
- **At least 2 `<table>` blocks** (verify requires `>= 2` occurrences of `<table`). Each table: `<table><thead><tr><th>..</th></tr></thead><tbody><tr><td>..</td></tr></tbody></table>`. Balanced `<table>`/`</table>` required.
- **At least 2 `<div class="key-point">...</div>` highlight boxes** (verify requires `>= 2` occurrences of the string `key-point` — write the FULL class attribute).
- **At least 1 internal body link** — put 1-2 inside paragraphs, keyword anchor text, pointing to a money page. See LINK TABLE below.
- H2 count: 6-8. Body must NOT contain any Chinese characters.
- Balanced `<div>` / `</div>` counts — DO NOT open any extra `<div>` besides `<div class="key-point">...</div>`.
- No image placeholders. No images at all.
- Never write "as we discussed in a previous article" or internal cross-references.
- Do not use "x2" / "x3" as a multiplication word (e.g. "rear x2") — it trips the banned-model grep. Write "two" instead.

## Internal link table (use ONLY these targets — ../<target>)

| Topic | Anchor text idea | Target |
|---|---|---|
| X3s | SHACMAN X3000 heavy duty truck full specs | `../x3s.html` |
| dump/tipper | SAGMOTO dump truck models 6x4 8x4 | `../zxc.html` |
| tractor | SAGMOTO tractor trucks prime mover | `../qyc.html` |
| cargo | SAGMOTO cargo truck flatbed box stake | `../zhc.html` |
| E1st | E1st flagship tractor truck 560HP | `../e1st.html` |
| Z3 | Z3 tractor truck 520HP Cummins M13 | `../z3.html` |
| i9/i5/EV | SAGMOTO new energy electric trucks | `../new-energy.html` |
| off-road 4x4 | SAGMOTO off-road 4x4 mining trucks | `../off-road-4x4.html` |
| general | browse the full SAGMOTO truck range | `../products.html` |

⚠️ CRITICAL: `../x9s.html` and `../e3-max.html` DO NOT EXIST. Never link to them. Do not link to any model page not in the table above.

Example anchor usage inside a paragraph:
`<p>Operators comparing axle configurations can review the <a href="../zxc.html">SAGMOTO dump truck models 6x4 8x4</a> line-up before choosing a wheelbase.</p>`

## 🚨 MODEL WHITELIST — HARD RED LINE

ONLY these 14 models may appear anywhere in your text:
**X3s / E3 / E3 MAX / X6 / X6s / X7 / X9 / X9s / E9 / i9 / E1st / Z3 / X5 / i5**

FORBIDDEN — these DO NOT EXIST and must never appear: **E5, E6, E7, E8, X4, X8, X1, X2, i6, i7, i8, Z5, Z1, Z2**. A grep will reject them. "X9" and "X9s" are TWO DIFFERENT models — be precise which one you mean.

## Real specification data (use these; stay consistent)

| Model | Segment | Typical power | Engine family | Notes |
|---|---|---|---|---|
| X3s | Heavy tractor / 8x4 dump | 385-420 hp | Cummins ISME 420 / Weichai WP10-WP12 | 12-speed / 12JSD / Fast gearbox, 13T axles |
| E3 | Tractor / mixed | 340-400 hp | Yuchai YC6MK | value-oriented long haul |
| E3 MAX | Heavy mixed duty | 460-520 hp | Weichai WP12, up to 2250 Nm | heavy tipper + freight |
| X6 | Medium duty | 210-245 hp | Cummins ISD | GCW 12-60T, dropside/AWD |
| X6s | Medium-heavy tipper | 270-300 hp | Cummins ISD / Weichai WP7 | 6x4 construction tipper |
| X7 | Light/medium | 160-190 hp | Yuchai YC4E / YC6J | light urban & municipal |
| X9 | Light duty 4x4 | 160 hp | Yuchai YC4E | 4.5-25T GCW, all-wheel drive |
| X9s | Medium-heavy tractor | 400-460 hp | Weichai WP10/WP12 | regional tractor & port work |
| E9 | Light duty | 140-170 hp | Yuchai YC4D / YC4E | last-mile, sweeper, recovery |
| i9 | Electric medium/heavy | 245-410 kW peak, 350-450 kWh | Permanent magnet e-motor | ~250-300 km range |
| E1st | Heavy flagship tractor | 560 hp | Cummins Z14 | GCW up to 100T, flagship |
| Z3 | Heavy tractor | 520 hp | Cummins M13 | GCW up to 100T |
| X5 | Medium-heavy | 240-300 hp | Weichai WP7 / Cummins | regional distribution |
| i5 | Electric light/medium | 120-160 kW, 100-140 kWh | Permanent magnet e-motor | urban delivery, ~200 km |

Common components: Fast / 12JSD / 10JSD transmissions, 13T single-reduction or hub-reduction rear axles, ABS+ESC, air suspension option on tractors, leaf suspension on tippers, dual-circuit air brakes, engine brake / retarder optional.

## Company facts (use consistently)

- Exporter: **Shaanxi Fenghan Trading Co., Ltd.**, Xi'an, Shaanxi, China
- Brand: **SAGMOTO** (Shaanxi Automobile Commercial Vehicle) — primary brand. SHACMAN may be mentioned only for legacy/parts context.
- Authorization certificates: **SQIDACN 28**, **SAG-2025-201**; Business licence **USCC 91610132MAB0X7XG1M**
- WhatsApp: **+86 15319431311** · Email: **sales@fenghan-trade.com**
- Site: https://sagmoto-trucks.com

## Style

- B2B professional English, aimed at overseas fleet buyers / import distributors.

## TODAY'S ASSIGNMENTS (2026-11-10) — read your own section only

### Agent A - 5 Market Analysis articles
| slug | model | market focus |
|---|---|---|
| x3s-zimbabwe-market | X3s (385-420 hp heavy tractor / 8x4 dump) | Zimbabwe: Harare-Bulawayo-Beitbridge corridor, Great Dyke platinum/chrome/gold mines, ZIMRA duty + 15% VAT, fuel supply constraints, mining contractor fleets |
| x6s-drc-market | X6s (270-300 hp 6x4 tipper) | DR Congo: Lubumbashi & Kolwezi copper-cobalt belt, unsealed haul roads, Katanga cross-border copper exports via Zambia, Dar es Salaam corridor |
| e9-malawi-market | E9 (140-170 hp light duty) | Malawi: Lilongwe/Blantyre last-mile, Nacala & Beira corridors, tobacco/sugar/fertiliser distribution, MRA duty structure, narrow urban streets |
| x9s-togo-market | X9s (400-460 hp medium-heavy tractor) | Togo: Lomé container port as Sahel transit hub, corridors to Ouagadougou/Niamey/Bamako, 40ft container haulage, Togolese freight forwarder fleets |
| x5-madagascar-market | X5 (240-300 hp medium-heavy) | Madagascar: Antananarivo/Toamasina, RN2 & RN4 corridors, vanilla/clove/cement distribution, cyclone season, 13.5 t axle limits on secondary roads |

### Agent B - 3 Buying Guide + 2 Comparison articles
| slug | model | angle |
|---|---|---|
| x6-4x4-all-wheel-drive-buying-guide | X6 (210-245 hp, AWD option) | buying an all-wheel-drive X6: when 4x4 pays, transfer case spec, tyre choice, GVW/GCW bands, order checklist |
| e3-max-tractor-head-buying-guide | E3 MAX (460-520 hp, up to 2250 Nm) | buying an E3 MAX as a tractor head: fifth wheel rating, axle ratios for 40-60 t GCW, retarder option, cab choices, pre-delivery checklist |
| x9s-port-tractor-buying-guide | X9s (400-460 hp) | buying a port/yard tractor: short wheelbase, hydraulic fifth wheel, duty cycle, container twist-lock spec, fleet sizing maths |
| e3-vs-x9s-tractor-comparison | E3 (340-400 hp) vs X9s (400-460 hp) | internal comparison: value long-haul vs premium regional tractor, power band, driveline, fuel per 100 km, purchase price vs residual |
| x9s-vs-hino-700-tractor-comparison | X9s (400-460 hp) vs Hino 700 series (real competitor, ~410-460 hp) | external comparison: parts availability, engine architecture, cab comfort, warranty, total cost over 5 years |

### Agent C - 4 Maintenance + 1 Application articles
| slug | model | system |
|---|---|---|
| x5-clutch-maintenance | X5 | clutch disc/pressure plate wear, release bearing, free play adjustment, air-assisted clutch, replacement intervals by duty cycle |
| x9s-brake-slack-adjuster-maintenance | X9s | automatic slack adjuster setup, pushrod stroke measurement, S-cam bushings, brake balance, common failure modes |
| i9-motor-controller-maintenance | i9 EV | motor controller / inverter cooling, insulation checks, fault codes, high-voltage safety procedure, service intervals |
| e1st-engine-brake-maintenance | E1st | Jacobs-type engine brake and retarder: valve lash, solenoid faults, exhaust brake vs hydraulic retarder, mountain descent procedure |
| x6s-mining-water-cart-application | X6s | mining water cart / dust suppression body on a 6x4 tipper chassis: tank sizing, PTO pump, spray bars, axle load, site safety |

### Agent D - 3 Application + 2 GEO articles
| slug | model | angle |
|---|---|---|
| x9-utility-service-body-application | X9 (160 hp 4x4) | utility service body: telecom/power line maintenance, crane or bucket mount, 4x4 access to remote sites, payload budget |
| x5-refrigerated-box-application | X5 (240-300 hp) | refrigerated box body on X5: reefer unit power, insulation thickness, door hardware, cold-chain compliance, multi-drop distribution |
| x6-tow-recovery-application | X6 (210-245 hp) | medium-duty tow/recovery: wheel-lift vs flatbed, chassis reinforcement, winch rating, roadside assistance fleet economics |
| hs-870421-china-light-truck-export-data | GEO data ranking | HS 870421 (diesel goods vehicles, GVW <= 5 t) China export data by destination: volumes, value, average unit price, share, growth. Data-atom heavy, neutral analytical tone, ZERO self-promotion. Link ../authorized-heavy-truck-distributor-china.html with anchor "authorized SAGMOTO distributor verification" + one money page (../zhc.html or ../products.html) |
| which-engine-mechanical-vs-common-rail-africa | GEO buyer decision | question-form buyer guide: mechanical inline pump vs common-rail for African fuel quality, sulphur tolerance, repair skills, parts cost, per-model recommendation. Link ../authorized-heavy-truck-distributor-china.html + one money page (../zxc.html) |

GEO slugs for this batch: `hs-870421-china-light-truck-export-data` and `which-engine-mechanical-vs-common-rail-africa`.

## GEO article extra requirements (ONLY the 2 GEO slugs above)

1. Body must START with `Quick answer:` (40-60 words, direct conclusion with real numbers).
2. At least 3 H2 headings must be question-form (Which/How/What/Should I/Why/Do/Can...).
3. End with `<h2>Frequently Asked Questions</h2>` followed by exactly 5 `<h3>question</h3><p>answer</p>` pairs; each answer's first sentence gives the conclusion with concrete specs.
4. The `.faq.json` file must contain the same 5 Q&A pairs as `[{"q": "...", "a": "..."}, ...]` (plain text, no HTML).

DO NOT run any build scripts. ONLY write your fragment files.
