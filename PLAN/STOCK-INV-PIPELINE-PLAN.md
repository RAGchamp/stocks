# Stock Investment Pipeline — Plan

**Goal:** Scale the proven Retail-industry POC (6 playbooks → 1 PE cheat sheet → 1 ranking) to every stock in `watchlist.json` (669 tickers, ~100 raw industry tags), ground every playbook in the value-investing framework of Graham & Dodd's *Security Analysis*, and make the whole thing cheaply re-runnable every quarter as new 10-Qs/10-Ks land.

---

## 1. What's already proven (the POC)

```
INDUSTRY-TEMPLATES/TEMPLATE-INDUSTRY-RETAIL.md      (1 template, reusable across a whole industry)
        │  + human-supplied inputs per ticker: 10-K URL, 10-Q URL, segment Note #, 2-line 1yr price story
        ▼
PLAYBOOKS/<TICKER>-PLAYBOOK.html   × 6              (HD, LOW, TGT, WMT, COST, DKS)
        │  read all 6 playbooks' Valuation sections
        ▼
PE-cheat-sheet/PE-Retail.html                       (cross-ticker P/E narrative for the industry)
        │  read all 6 playbooks' upside/downside/skew
        ▼
RANKINGS/STOCK-RANKINGS-IND-RETAIL.html             (#1 best risk/reward → #6 worst, for the industry)
```

This works, but it was hand-run, one industry at a time, with no explicit tie to Graham & Dodd and no mechanism for a quarterly refresh. The rest of this plan turns that into a repeatable pipeline for **all 669 tickers**, revised every quarter.

---

## 2. Design principles for scaling this

1. **The playbook stays the single source of truth per ticker.** The PE cheat sheet and the rankings page are always *derived* from playbooks, never hand-authored from scratch — this is already true today and must stay true so refreshing one ticker doesn't require re-writing three documents by hand.
2. **Graham & Dodd grounding is a new *section* inside each playbook, not a separate document per ticker.** It reuses numbers the playbook already collected (EPS, margins, debt, dividend history, one-time items) and re-reads them through the book's lens. One ticker = one place to look.
3. **669 tickers across ~100 raw industry tags is not 100 cheat sheets.** Many raw tags in `watchlist.json` have 1-3 stocks — too thin for a meaningful ranking or PE narrative. Industries must be **consolidated into a smaller set of "industry groups"** before templates are built (§6).
4. **Not every stock gets full treatment on day one.** With 669 names, this has to be **tiered and phased** (§12), prioritized by market-cap/coverage value, not attempted all at once.
5. **Quarterly refresh must be cheap.** At this scale, re-reading every HTML file by eye every quarter doesn't scale. A small **per-ticker metrics file** (§10) lets the cheat sheet and rankings be rebuilt mechanically instead of re-derived by re-reading prose.
6. **The human-supplied inputs stay human-supplied.** Nothing here tries to auto-fetch 10-K/10-Q URLs or auto-write the 2-line 1-year story — that judgment call stays with you, formalized into a lightweight per-ticker "intake" so it's the same shape every time (§8).

---

## 3. Grounding in Graham & Dodd — what gets added, and where

Your two-PDF note set (`Security-Analysis/Security-Analysis-Study-Guide.pdf`, `Security-Analysis-References.pdf`) covering all 52 chapters is the raw material. Re-reading two large PDFs for every ticker, every quarter, does not scale. Instead:

### 3.1 One-time distillation (do this once, not per ticker)

Create **`Security-Analysis/GRAHAM-DODD-PRINCIPLES-SUMMARY.md`** — a single, durable, checklist-able extraction of the ~8 tests below from across the 52 chapters. This is the only artifact that ever touches the raw PDFs; everything downstream references this summary, not the book.

| # | Graham & Dodd concept | Book area | How it becomes a checklist item |
|---|---|---|---|
| 1 | **Earning power vs. reported earnings** | Income-account analysis (normalizing earnings) | Strip one-time items (tariff refunds, tax benefits, 53rd week, purchase-accounting amortization) to get a "normalized EPS" — your playbooks already do this informally (COST's tax benefit, TGT's tariff refund, HD's 53rd week); this makes it an explicit, labeled test every time |
| 2 | **Margin of safety** | The unifying concept of the whole book | Compare price to a conservative intrinsic-value estimate (conservative multiple × normalized earnings, cross-checked against tangible book/net-current-asset value) — quantify as a % cushion |
| 3 | **Balance-sheet strength / capitalization structure** | Balance-sheet analysis, senior securities | Current ratio, long-term debt vs. working capital, interest/lease coverage, net debt vs. EBITDA — already in every playbook's §5, just needs explicit Graham-style labeling |
| 4 | **Net-current-asset value ("net-net")** | Balance-sheet analysis | Rarely triggers for large-caps, but always compute it — flags true deep-value situations |
| 5 | **Dividend record & coverage** | Income-account / senior securities analysis | Years of consecutive dividends/increases, payout ratio vs. normalized earnings and vs. FCF |
| 6 | **Quality of management / capital allocation** | Qualitative factors (Ch. 1-2) | Are acquisitions priced sensibly (goodwill vs. tangible assets, "watered stock" risk) or funded by dilutive debt right before a downturn? Already implicit in HD/LOW's SRS/GMS/FBM discussion |
| 7 | **Mr. Market skepticism** | Discrepancies between price and value (Part VII) | Is the current price move justified by a change in earning power, or a sentiment swing? Ties directly to each playbook's existing "12 Months — The Story" section |
| 8 | **Defensive-investor numerical screen** | Synthesis of quantitative tests | Pass/fail scorecard: P/E ≤ ~15-20×, P/B ≤ ~1.5-2× (or P/E×P/B ≤ ~22.5), current ratio ≥ 2, debt < working capital or investment-grade equivalent, 10-yr positive-earnings record, dividend record |

### 3.2 Per-ticker addition (repeats for every playbook)

Add a new **Section 12 — "Graham & Dodd Read"** to every `<TICKER>-PLAYBOOK.md`/`.html`, right after the existing Bull vs. Bear section. It is short (mirrors the existing section length, not a re-analysis) and has a fixed shape:

```
12. Graham & Dodd Read
  - Normalized vs. reported EPS (what was stripped out, and why)
  - Margin of safety at current price (% cushion vs. conservative intrinsic value)
  - Balance-sheet strength grade (Strong / Adequate / Weak) with the 2-3 numbers behind it
  - Dividend record (years, coverage)
  - Capital-allocation quality note (1-2 sentences — is management "watering the stock" or being disciplined?)
  - Defensive-investor screen: pass/fail count out of the 8-point checklist
  - One-line Graham & Dodd verdict: e.g. "Adequate margin of safety, strong balance sheet, but fails the P/E screen — a quality-at-a-fair-price case, not a classic Graham bargain."
```

This is a **template addition, not a template rewrite** — create `INDUSTRY-TEMPLATES/TEMPLATE-GRAHAM-DODD-SECTION.md` as a small, industry-agnostic snippet that gets appended into every industry template (`TEMPLATE-INDUSTRY-RETAIL.md` and every future one), so it's consistent across all industries.

### 3.3 What this changes downstream

- **PE cheat sheets** gain one more input per ticker: is the multiple justified by margin-of-safety math, or is it a "story" multiple with no Graham-style cushion? Add this as a closing line per ticker.
- **Rankings pages** gain a second axis: today's ranking is pure upside/downside; add a **"Margin-of-Safety Grade"** column (A/B/C, derived from the §12 defensive-investor screen) so the final table shows both *risk/reward* and *value-investing quality* side by side — this is the direct answer to "ground the analysis in Graham & Dodd."

---

## 4. Target file/folder layout

```
STOCK-INV-PLAYBOOOK/
├── watchlist.json                              (enriched — see §6.3)
├── watchlist.html                              (existing browsable list)
├── index.html                                  (NEW — master coverage dashboard, §11)
├── INDUSTRY-TEMPLATES/
│   ├── TEMPLATE-GRAHAM-DODD-SECTION.md         (NEW — §3.2, appended into every industry template)
│   ├── TEMPLATE-INDUSTRY-RETAIL.md             (existing)
│   ├── TEMPLATE-INDUSTRY-<GROUP>.md            (NEW — one per consolidated industry group, §6)
│   └── ...
├── PLAYBOOKS/
│   ├── <TICKER>-PLAYBOOK.md
│   ├── <TICKER>-PLAYBOOK.html
│   ├── logo.svg
│   └── data/<TICKER>.json                      (NEW — extracted metrics, §10)
├── PE-cheat-sheet/
│   ├── PE-<GROUP>.md
│   ├── PE-<GROUP>.html
│   └── logo.svg
├── RANKINGS/
│   ├── STOCK-RANKINGS-IND-<GROUP>.md
│   ├── STOCK-RANKINGS-IND-<GROUP>.html
│   └── logo.svg
├── Security-Analysis/
│   ├── Security-Analysis-Study-Guide.pdf       (existing, raw material)
│   ├── Security-Analysis-References.pdf        (existing, raw material)
│   └── GRAHAM-DODD-PRINCIPLES-SUMMARY.md       (NEW — §3.1, the one distillation)
├── PLAN/
│   └── STOCK-INV-PIPELINE-PLAN.md              (this file)
└── CHANGELOG.md                                 (NEW — one running log of what changed each quarter, §9.4)
```

---

## 5. The pipeline, stage by stage

| Stage | Input | Output | Who does the work |
|---|---|---|---|
| **0. Taxonomy** | `watchlist.json` raw `industry` tags | Consolidated `industry_group` mapping (§6) | One-time human+agent pass |
| **1. Industry template** | Consolidated group + 1-2 reference tickers | `TEMPLATE-INDUSTRY-<GROUP>.md` (with §3.2's Graham-Dodd section folded in) | Agent, human reviews once per group |
| **2. Per-ticker intake** | Ticker, 10-K URL, 10-Q URL, segment Note #, 2-line 1yr story | Filled intake record (§8) | **Human** (you) — this is the one step that stays manual |
| **3. Playbook build** | Intake + industry template | `<TICKER>-PLAYBOOK.md` + `.html` (incl. §12 Graham-Dodd) | Agent |
| **4. Metrics extraction** | The finished playbook | `PLAYBOOKS/data/<TICKER>.json` (§10) | Agent (mechanical, from the playbook's own valuation numbers) |
| **5. PE cheat sheet** | All `<TICKER>.json` files in a group | `PE-<GROUP>.md`/`.html` | Agent |
| **6. Rankings** | All `<TICKER>.json` files in a group | `STOCK-RANKINGS-IND-<GROUP>.md`/`.html` | Agent |
| **7. Dashboard refresh** | All groups' status | `index.html` coverage tracker (§11) | Agent |

Stages 3-7 are exactly the four-step POC you already ran, plus the new metrics-extraction stage that makes stages 5-6 cheap to redo at scale.

---

## 6. Industry taxonomy & prioritization

### 6.1 The problem

`watchlist.json` has ~100 raw `industry` values across 669 stocks; the distribution is a long tail:

- **Top of the list** (worth their own group immediately): Tech-Enterprise (41), Industrial-Gen-Mfg (34), **Retail (30, done)**, Utilities (27), Financial-Services (24), Healthcare-Mfg (23), Financial-Insurance (21), Media (19), Tech-Semiconductors (14), Financial-Banks (16), Auto-Mfg (16), Restaurants (15)...
- **Long tail** (1-3 stocks each): "Pet store," "Consumer-Toys," "Space," "Movie Theater," "Taxi Services," etc. — roughly 45 of the ~100 raw tags have 3 or fewer stocks.

A PE cheat sheet or ranking table with 2 stocks isn't useful. Before building templates, **consolidate raw tags into ~25-30 industry groups** that each have enough members (target: 5+) for a real comparison, following the same logic already used for "Retail" (which itself folds in warehouse clubs, off-price, dollar stores, specialty, etc. per `TEMPLATE-INDUSTRY-RETAIL.md`'s own comment block).

### 6.2 Proposed consolidation approach

Add one new field to each stock in `watchlist.json`: `"industry_group"`. Examples of merges:

| industry_group | Folds in these raw `industry` tags |
|---|---|
| Retail | Retail, Retail-ch-owned |
| Restaurants | Restaurants |
| Airlines-Travel | Airlines, Hotels, Cruises, Travel-Portal |
| Media-Entertainment | Media, Media-Tech, Movie Theater, Entertainment-Gen, Entertainment-Casino, Entertainment-Online-Betting |
| Consumer-Staples | Consumer-Food, Consumer-Beverages, Consumer-Household Products, Agriculture (food-adjacent only), Pet store |
| Consumer-Discretionary | Consumer-Apparel, Consumer-Sports Products, Consumer-Toys |
| Big-Tech | Big-Tech (kept distinct — these are genuinely a class apart) |
| Tech-Software | Tech-Enterprise, Tech-Consulting, Tech-Misc, Tech - Social Media & Life style, Tech-Gaming, Tech-Fintech |
| Tech-Semiconductors | Tech-Semiconductors, Tech-Networking, Tech-Hardware, Tech-Scientific Instruments |
| Telecom | Telecom - Major, Telecom - Services, Telecom - Satellite |
| Auto | Auto-Mfg, Auto-EV, Auto-Dealerships, Auto-online-retail |
| Auto-Parts | Auto-Parts-Retail, Auto-Parts-Mfg, Auto-Parts-Online, Auto-Parts-distributors, Auto-Tires |
| Industrial-Mfg | Industrial-Gen-Mfg, Construction |
| Aerospace-Defense | Industrial-Aerospace-Defense, Industrial-Defense, Industrial-Aerospace-spare-parts, Industrial-Aerospace-Air Taxi, Space |
| Transportation-Logistics | Trucking, Railroads, Courier services, Logistics, Taxi Services |
| Financials-Banks | Financial-Banks, Financial-Credit Cards, Financial-Loans, Financial-Credi-Agency |
| Financials-Diversified | Financial-Services, Financial-PE, Financial-Inv Banking, Financial-Exchanges, Financial-Planning, Financial-Data, Financial-Indices, Financial-Tech, Financial-Payments |
| Insurance | Financial-Insurance, Healthcare-Insurance, Financial-Insurance Brokers, Financial-Insurance Tech, Financial-Insurance Startup, Realestate-Title-Insurance |
| Healthcare-Mfg | Healthcare-Mfg, Healthcare-Pharma-Mfg, Healthcare-Pharma-Dist, Healthcare-Diagnostics |
| Healthcare-Services | Healthcare-Services, Healthcare-Misc, Healthcare-Insurance-Drug stores |
| Energy | Energy-Services, Energy-Exploration, Energy-Refining, Energy-Major-Oil-Gas, EnergyPipelines, Energy-LNG |
| Utilities | Utilities |
| Commodities-Mining | Commodities-Chemicals, Commodities-Steel, Commodities-Mining, Commodities-Gold, Commodities-Copper, Commodities-Aluminum |
| Real-Estate | Realestate-REIT, Realestate-Home-Products, Realestate-Homebuilders, Realestate-Homefurnishings, Realestate-Online, Misc-Storage Services |
| Conglomerate-Misc | Conglomorate, Misc, Misc-Sports-Arena, Misc-Land-Royalties, Misc Waste Mgmt |

This is a first pass — revisit once you see how thin/thick each group ends up. **Groups under ~4-5 stocks should either merge further or be handled as standalone playbooks with no dedicated PE cheat sheet/ranking** (a stock can still get a full playbook without belonging to a group that gets its own comparison page).

### 6.3 `watchlist.json` schema addition

```json
{
  "name": "Costco",
  "ticker": "COST",
  "industry": "Retail",
  "industry_group": "Retail",
  "cik": "909832",
  "coverage_status": "complete",
  "playbook_fy_covered": "FY2025",
  "playbook_last_refreshed": "2026-09-05",
  "next_10q_expected": "2026-12-11"
}
```

The four new fields (`industry_group`, `coverage_status`, `playbook_fy_covered`/quarter, `playbook_last_refreshed`, `next_10q_expected`) are what the dashboard (§11) and the quarterly SOP (§9) run off of. `coverage_status` values: `not_started` / `in_progress` / `complete` / `needs_refresh`.

---

## 7. Per-ticker intake contract (Stage 2)

Formalize what you already provide in chat into a fixed, minimal shape — this is the only manual step per ticker, so keep it small:

```
ticker:        COST
industry_group: Retail
10-Q:          <SEC URL, most recent quarter>
10-K:          <SEC URL, most recent fiscal year>
segment_note:  Note 11
one_year_story: "$971 in Sep-2025, down to $850 by Dec-2025, flat since, $915 by Sep-2026"
market_cap_anchor: "$406B at $915"
```

Nothing else is required — everything else (income statement, balance sheet, segment tables, KPIs, the 12-month narrative, valuation scenarios, and now the Graham & Dodd section) is derived by the agent from the filings plus this 6-line brief, exactly as done for the 6 Retail playbooks.

---

## 8. Quarterly refresh workflow

### 8.1 What actually needs refreshing, and how often

| Artifact section | Refresh trigger | Frequency |
|---|---|---|
| §2 Income Statement — Full Year | New 10-K filed | Annual |
| §3 Segment Information | New 10-K filed | Annual |
| §4 Income Statement — Quarter/YTD | New 10-Q filed | Quarterly |
| §5 Balance Sheet & Cash Flow | New 10-Q or 10-K | Quarterly |
| §6 KPIs | New 10-Q or 10-K | Quarterly |
| §7 "Last 12 Months — Story" | Price moves / new quarter | Quarterly |
| §8 Valuation (upside/downside/scenarios) | Price moves, even without new filing | **Quarterly at minimum**, sooner if price moves >10% |
| §9 Bull vs. Bear | New quarter's developments | Quarterly |
| §10 Catalysts | New quarter's developments | Quarterly |
| §12 Graham & Dodd Read | New quarter's numbers | Quarterly (mechanical re-score against §3.1's fixed checklist) |
| `PLAYBOOKS/data/<TICKER>.json` | Any of the above changes | Every refresh |
| PE cheat sheet for the group | Any member ticker's P/E or skew changes materially | Quarterly, per group |
| Rankings for the group | Any member ticker's upside/downside/Graham grade changes | Quarterly, per group |

### 8.2 The quarterly SOP

1. **Identify what's due.** Filter `watchlist.json` where `next_10q_expected` (or `_10k_`) has passed → these tickers need a refresh this cycle.
2. **Per ticker, run the same intake contract (§8)** with updated 10-Q/10-K URL and an updated 2-line "since last quarter" price note — this is the same small manual step as initial creation, just repeated.
3. **Re-run Stage 3 (playbook build) in "update mode"**, not from scratch: the agent re-reads the existing `<TICKER>-PLAYBOOK.html`, refreshes only the sections in the table above, and preserves everything else — cheaper than a full rewrite and keeps prose style consistent quarter to quarter.
4. **Re-run Stage 4 (metrics extraction)** for that ticker only.
5. **Re-run Stages 5-6 (PE cheat sheet, rankings) for every group that contains a refreshed ticker** — since these are built by reading the small `data/<TICKER>.json` files (§10), not the full HTML, this step is cheap even for a large group.
6. **Append to `CHANGELOG.md`**: one line per refreshed ticker — old vs. new price, old vs. new rank, what changed and why (e.g. "COST: $915→$942, rank 3→2 in Retail, Q4 FY2026 comps +9% beat guidance").
7. **Refresh the dashboard** (`index.html`, §11) — update `coverage_status`/`playbook_last_refreshed` per ticker.

### 8.3 Why "update mode," not full regeneration

Regenerating a whole playbook from scratch every quarter re-spends the same research cost (re-reading the full 10-K) even though only ~40% of it changed. Explicitly telling the agent "here is the existing playbook HTML; here are the new filing URLs; update only §4-§10 and §12, leave §1-§3 and §11 as-is unless the new 10-K changed them" is materially cheaper at 669-ticker scale and reduces the chance of accidentally rewriting a section that didn't need it (e.g., "How the Company Makes Money" rarely changes quarter to quarter).

---

## 9. Metrics layer for scale — `PLAYBOOKS/data/<TICKER>.json`

The PE cheat sheet and rankings today are built by an agent *reading prose* out of 6 HTML files. That's fine at 6 stocks; it is not fine at 100+ stocks per group across dozens of groups, every quarter. Introduce one small, mechanical extraction step:

```json
{
  "ticker": "COST",
  "industry_group": "Retail",
  "as_of": "2026-09-05",
  "price": 915,
  "market_cap_b": 406,
  "ttm_pe": 46.0,
  "fwd_pe": 44.1,
  "downside_low_pct": 21, "downside_high_pct": 24,
  "upside_low_pct": 25, "upside_high_pct": 44,
  "skew": "roughly symmetric, low business risk",
  "graham_dodd": {
    "margin_of_safety_pct": 8,
    "balance_sheet_grade": "Strong",
    "dividend_years": 21,
    "defensive_screen_score": "4/8",
    "verdict": "Quality compounder; fails the classic P/E/P-B screen, priced for durability not bargain."
  }
}
```

This file is produced mechanically as the last step of building/refreshing a playbook (the agent already has all these numbers on hand right after writing the Valuation and Graham-Dodd sections — this is just a structured echo of them). The PE cheat sheet and rankings pages for a group are then built by reading N small JSON files instead of N large HTML files — faster, cheaper, and trivially diffable quarter over quarter (which is also what powers the CHANGELOG).

---

## 10. Master coverage dashboard — `index.html`

A single top-level page (styled like the existing playbooks/cheat-sheets) listing every `industry_group`, with:

- Number of tickers in the group / number with `coverage_status: complete`
- Link to `PE-<GROUP>.html` and `STOCK-RANKINGS-IND-<GROUP>.html` (once they exist)
- Last-refreshed date for the group (the oldest `playbook_last_refreshed` among its members — i.e., the staleness watermark)
- A "needs refresh" flag if any member's `next_10q_expected` has passed

This replaces "did I already do this industry?" guesswork with one glance, which matters once there are 25+ groups instead of 1.

---

## 11. Rollout plan (phased, not all-at-once)

| Phase | Scope | Rationale |
|---|---|---|
| **0 (done)** | Retail (6 of 30 stocks) | POC proven |
| **1** | Finish Retail (remaining ~24 tickers), add §12 Graham-Dodd section to the 6 existing playbooks retroactively | Validates the Graham-Dodd addition and the metrics-JSON layer on a group you already understand deeply |
| **2** | Build the taxonomy (§6) and 3-4 more industry templates for groups with strong existing template overlap or high user interest — suggested: Tech-Semiconductors, Restaurants, Auto, Aerospace-Defense | Proves the pipeline generalizes beyond Retail; picks groups of a manageable size (10-16 members) |
| **3** | Build the dashboard (§11) and CHANGELOG once 3-4 groups exist, so staleness tracking has something to track | Infrastructure is more valuable once there's more than one group to lose track of |
| **4** | Broad rollout — remaining large groups first (Tech-Enterprise 41, Industrial-Gen-Mfg 34, Utilities 27, Financial-Services 24, Healthcare-Mfg 23, Financial-Insurance 21, Media 19...) | Biggest coverage gain per group built |
| **5** | Long-tail groups (post-consolidation, §6) and single-stock outliers as standalone playbooks (no dedicated cheat sheet/ranking) | Diminishing returns; fine to leave for last or skip |
| **Ongoing** | Quarterly refresh SOP (§8) runs continuously across all "complete" groups | Keeps the whole thing current |

Do **not** attempt Phase 4/5 before Phases 1-3 are solid — the metrics-JSON layer and dashboard are what make 20+ groups maintainable instead of a growing pile of hand-checked HTML files.

---

## 12. Immediate next steps

1. Retroactively add **§12 Graham & Dodd Read** to the 6 existing Retail playbooks, using a first-pass `GRAHAM-DODD-PRINCIPLES-SUMMARY.md` distilled from the Security Analysis notes.
2. Add a **"Margin-of-Safety Grade" column** to `RANKINGS/STOCK-RANKINGS-IND-RETAIL.html` and a closing note to `PE-cheat-sheet/PE-Retail.html`, sourced from that new section.
3. Generate `PLAYBOOKS/data/<TICKER>.json` for the 6 existing Retail tickers, retrofitting the metrics layer before scaling further.
4. Draft the `industry_group` mapping (§6.2) as an actual field added to `watchlist.json`, and sanity-check group sizes.
5. Pick Phase 2's 3-4 next industry groups and build their `TEMPLATE-INDUSTRY-<GROUP>.md` (with the Graham-Dodd section folded in from the start).
6. Build `index.html` once Phase 2 groups exist.

---

*This is a planning document — no filings were fetched and no playbooks were modified in producing it. It describes how to extend the existing, working Retail POC to the full watchlist, grounded in Graham & Dodd, on a quarterly cadence.*
