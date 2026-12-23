# SHARED BRIEF — 2026-11-03 batch (20 articles)

Repo root: `C:\Users\69498\WorkBuddy\20260605101515\sagmoto-repo`
Builder module: `C:\Users\69498\WorkBuddy\20260605101515\sagmoto-repo\_build\nov03_lib.py`

You write ONE Python file: `C:\Users\69498\WorkBuddy\20260605101515\sagmoto-repo\_build\nov03_batch_<X>.py`

## File skeleton (copy exactly, fill in ARTICLES)

```python
# -*- coding: utf-8 -*-
"""Batch X: <description> (2026-11-03)."""
import sys, os
sys.path.insert(0, os.path.dirname(__file__))
from nov03_lib import build_article, word_count

OUT = r"C:\Users\69498\WorkBuddy\20260605101515\sagmoto-repo\blog"

ARTICLES = []

ARTICLES.append({
    "slug": "<slug>",
    "title": "<English title>",
    "desc": "<150-160 characters, unique>",
    "keywords": "<comma separated, must include the SAGMOTO model name>",
    "category": "<Market Analysis | Buying Guide | Comparison Guide | Maintenance | Industry Application | Buyer Decision>",
    "read_mins": 9,
    "body": """
<h2>...</h2>
<p>...</p>
...
""",
    "cta_h": "<short CTA heading, DIFFERENT wording per article>",
    "cta_p": "<one sentence, DIFFERENT wording per article>",
})

# for GEO articles ONLY, also add:
#     "faqs": [("Question one?", "Answer one..."), ... 5 items ...],

if __name__ == "__main__":
    for a in ARTICLES:
        slug = build_article(a, OUT)
        print(slug, "words:", word_count(a["body"]))
```

⚠️ DO NOT RUN build.py, verify.py or update.py yourself. Only write your batch file. Never run `python` on anything except optionally `python nov03_batch_X.py` to check it parses (preferred: don't run at all, the orchestrator builds).

## Body requirements (verify.py enforces ALL of these)

- **Body word count 1580-1780 words** of visible prose (HTML tags stripped). Aim 1650+. Word counts are MEASURED AFTER STRIPPING TAGS — do NOT trust your own estimate. Agents historically self-report ~150-200 words too high. Tables count too (their cell text is stripped too), but write real prose: WRITE LONG.
- **At least 2 `<table>` blocks** (verify requires `>= 2` occurrences of `<table`). Each table: `<table>\n<tr><th>..</th></tr>\n<tr><td>..</td></tr>\n</table>`.
- **At least 2 `<div class="key-point">...</div>` boxes** (verify counts the string `key-point`, so write the FULL div with class attribute).
- **At least 1 internal body link** — 1-2 inside paragraphs, keyword anchor text, target from LINK TABLE below. Counted by regex `href="../<slug>.html"` inside the body.
- H2 count: 6-8. Body must NOT contain any Chinese characters.
- Balanced `<div>` / `</div>` — DO NOT open any extra `<div>` besides `<div class="key-point">...</div>`.
- No images, no image placeholders.
- Never write "as we discussed in a previous article" or internal cross-references.
- meta `desc`: 150-160 chars, no `:` inside the value. It must be unique across the site.

## Internal link table (use ONLY these targets — `../<target>`)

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

Other model pages that DO exist and may be linked: `../x5.html` `../x6.html` `../x6s.html` `../x7.html` `../x9.html` `../e3.html` `../e9.html` `../i5.html` `../i9.html`
⚠️ CRITICAL: `../x9s.html` and `../e3-max.html` DO NOT EXIST. Never link to them.

## 🚨 MODEL WHITELIST — HARD RED LINE

ONLY these 14 models may appear anywhere in your text:
**X3s / E3 / E3 MAX / X6 / X6s / X7 / X9 / X9s / E9 / i9 / E1st / Z3 / X5 / i5**

FORBIDDEN — these DO NOT EXIST: **E5, E6, E7, E8, X4, X8, X1, X2, i6, i7, i8, Z5, Z1, Z2**. A grep rejects them.
Also avoid literal "x2"/"x3" multiplicand strings (they trip the banned-model regex) — write "two rear axles" / "rear tandem" instead.
"X9" and "X9s" are TWO DIFFERENT models — be precise.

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
- Brand: **SAGMOTO** (Shaanxi Automobile Commercial Vehicle). SHACMAN only for legacy/parts context.
- Authorization certificates: **SQIDACN 28**, **SAG-2025-201**; Business licence **USCC 91610132MAB0X7XG1M**
- WhatsApp: **+86 15319431311** · Email: **sales@fenghan-trade.com**
- Site: https://sagmoto-trucks.com
- Verification / authorization page inside the blog's parent site: `../authorized-heavy-truck-distributor-china.html` (use for GEO verification articles)

## Style

- B2B professional English, aimed at overseas fleet buyers / import distributors.
- Dense, concrete, numbers-heavy. Real parameters, real place names (cities, ports, corridors), plausible realistic figures.
- No marketing fluff, no exclamation marks, no "game-changer".
- **Do NOT reuse boilerplate paragraphs across articles** — a duplicate-sentence scan compares all 20 articles in this batch AND against 895 pre-existing site articles. Every sentence must be original wording. Never repeat a generic "cost per tonne delivered over the working life" style paragraph.

## GEO articles only — extra mandatory rules

1. First paragraph MUST literally begin with `Quick answer:` — write `<p>Quick answer: ...</p>` as the FIRST element of the body (verifier strips tags then checks body STARTS with `Quick answer:`). 40-60 word direct answer.
2. At least 3 of the `<h2>` headings must be question-form (Which / How / What / Should / When / Why / Do / Is / Are / Can).
3. Final section `<h2>Frequently Asked Questions</h2>` + exactly 5 `<h3>` questions each followed by a `<p>` answer. Each answer's first sentence gives the conclusion directly with concrete numbers (model / hp / tonnes).
4. Put the same 5 Q&A into the dict as `"faqs": [("Q?", "A..."), ...]` — the builder then emits the FAQPage JSON-LD automatically. Do NOT hand-write a FAQ schema.
