# SHARED BRIEF - 2026-11-06 batch (20 articles)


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

- **Body word count 1550-1750 words** of visible prose (HTML tags stripped). Aim 1620+. Word counts are MEASURED AFTER STRIPPING TAGS — do NOT trust your own estimate. When in doubt write more. Agents historically self-report ~150 words too high. WRITE LONG.
- **At least 2 `<table>` blocks** (verify requires `>= 2` occurrences of `<table`). Each table: `<table><thead><tr><th>..</th></tr></thead><tbody><tr><td>..</td></tr></tbody></table>`. Use `thead`/`tbody`? Optional but balanced `<table>`/`</table>` required.
- **At least 2 `<div class="key-point">...</div>` highlight boxes** (verify requires `>= 2` occurrences of the string `key-point` — so write the FULL class attribute, not just "key-point").
- **At least 1 internal body link** — put 1-2 inside paragraphs, keyword anchor text, pointing to a money page. See LINK TABLE below. Link count is counted by regex `href="../<slug>.html"` inside the body.
- H2 count: 6-8. Body must NOT contain any Chinese characters.
- Balanced `<div>` / `</div>` counts — DO NOT open any extra `<div>` besides `<div class="key-point">...</div>`.
- No image placeholders. No images at all.
- Never write "as we discussed in a previous article" or internal cross-references.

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
- Dense, concrete, numbers-heavy. Real parameters, real地名 (cities, ports, mines,corridors), plausible realistic figures.
- No marketing fluff, no exclamation marks, no "game-changer", no em-dash-heavy prose.
- Vary sentence structure and vocabulary. **Do NOT reuse boilerplate paragraphs about the exporting company across articles** — a duplicate-sentence scan compares all 20 articles in this batch and also against the pre-existing site content. Every introductory sentence about Shaanxi Fenghan Trading must be worded differently in every one of your articles, and different from anything already on the site.

## GEO articles only — extra mandatory rules

1. First paragraph MUST literally begin with `Quick answer:` followed by a 40-60 word direct answer. Format: `<p><strong>Quick answer:</strong> ...</p>` — no, use plain `<p>Quick answer: ...</p>` (the verifier strips tags then checks the body STARTS with `Quick answer:`).
2. At least 3 of the `<h2>` headings must be question-form, starting with Which / How / What / Should / When / Why / Do / Is / Are / Can.
3. Must include a final section `<h2>Frequently Asked Questions</h2>` followed by exactly 5 `<h3>` questions, each followed by a `<p>` answer. Each answer's first sentence must give the conclusion directly with concrete numbers (model / hp / tonnes).
4. Write the 5 Q&A into `<slug>.faq.json` matching the body exactly.

Everything else applies to all articles.

## TODAY'S ASSIGNMENTS (2026-11-06)

### Agent A - 5 Market Analysis articles
| slug | model | market |
|---|---|---|
| x9s-zambia-market | X9s (400-460 hp medium-heavy tractor) | Zambia (Copperbelt mining, TAZARA corridor, Durban/Dar es Salaam ports) |
| x6-mozambique-market | X6 (210-245 hp medium duty) | Mozambique (Maputo/Beira/Nacala ports, coal Tete, agri) |
| z3-tanzania-market | Z3 (520 hp Cummins M13 heavy tractor) | Tanzania (Dar es Salaam port, central corridor to DRC/Zambia) |
| x7-senegal-market | X7 (160-190 hp light/medium) | Senegal (Dakar port, municipal, peanut/agri logistics) |
| e3-angola-market | E3 (340-400 hp value tractor) | Angola (Luanda, Lobito corridor, oil & mining reconstruction) |

### Agent B - 3 Buying Guide + 2 Comparison articles
| slug | model | angle |
|---|---|---|
| x9s-angola-buying-guide | X9s | import process, customs, specs for Angola |
| i5-mozambique-electric-buying-guide | i5 EV (120-160 kW) | electric light truck import, charging in Mozambique |
| e9-tanzania-buying-guide | E9 (140-170 hp light duty) | light truck import, Dar es Salaam clearance |
| e1st-vs-x9s-comparison | E1st (560 hp) vs X9s (400-460 hp) | internal comparison: flagship vs regional heavy tractor |
| x7-vs-dongfeng-captain-comparison | X7 vs Dongfeng Captain (real light truck) | external comparison light-duty |

### Agent C - 4 Maintenance + 1 Application articles
| slug | model | system |
|---|---|---|
| e9-differential-axle-maintenance | E9 | differential & drive axle service |
| x7-power-steering-maintenance | X7 | power steering pump/box service |
| i9-battery-thermal-management-maintenance | i9 EV | battery cooling/thermal system |
| x6s-pto-maintenance | X6s tipper | PTO & hydraulic pump service |
| x6-airport-ground-support-application | X6 | airport ground support / catering / service trucks |

### Agent D - 3 Application + 2 GEO articles
| slug | model | angle |
|---|---|---|
| i9-electric-quarry-haulage-application | i9 EV | short-haul quarry/regenerative downhill duty |
| e1st-oilfield-equipment-transport-application | E1st | oilfield equipment & rig moves |
| z3-refrigerated-transport-application | Z3 | reefer trailer long-haul cold chain |
| china-dump-truck-export-data-hs-870410 | GEO data ranking | HS 870410 off-highway dump truck export data by destination, data-atom heavy, neutral tone, internal-link authorized-heavy-truck-distributor-china.html AND 1 money page |
| how-to-budget-truck-spare-parts-cost-per-year | GEO buyer decision | annual spare-parts budgeting per truck, concrete numbers per model, internal-link 1 money page |

GEO links: for GEO articles use `../authorized-heavy-truck-distributor-china.html` with anchor like "authorized SAGMOTO distributor verification" plus one money-page link from the link table.

DO NOT run any build scripts. ONLY write your fragment files.
