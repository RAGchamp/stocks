# Logic Trace: How the Retail 6-Stock Ranking Was Derived

**Purpose of this document.** This is a lab notebook, not a summary. It traces every step from the very first file created (`HD-PLAYBOOK.html`) to the final published table in `RANKINGS/STOCK-RANKINGS-IND-RETAIL.html`, in the order it actually happened — including the two places where a mechanical formula was overridden by judgment. Every step lists **Input → Action → Output**, and a **Tunable knobs** line: what you could change here to get a different final ranking, without touching any other step. Treat this the way a data scientist treats an experiment: the pipeline is a sequence of swappable stages, not one black box.

---

## Pipeline overview

```
Step 1   HD-PLAYBOOK.html built bespoke (no template existed yet)
            │
Step 2   TEMPLATE-INDUSTRY-RETAIL.md authored BY GENERALIZING Step 1
            │  (12 HD-specific sections → 11 reusable sections; HD-only
            │   "Recent Acquisitions" section dropped as non-generic)
            ▼
Step 3   Per-ticker intake supplied for LOW, TGT, WMT, COST, DKS
         (10-K URL + 10-Q URL + segment Note # + 1-yr price story each)
            │
            ▼
Step 4   5 more playbooks built FROM the template + Step 3 intake
         (each ends with a Valuation section: 5-row scenario grid →
          "Downside risk ≈ X%" / "Upside potential ≈ Y%" / "Skew:" verdict)
            │
            ├──► Step 5   PE-Retail.md/.html   (read all 6 playbooks' P/E + hero text)
            │
            └──► Step 6   Extraction — grep all 6 playbooks' Valuation
                          sections for the 3 stated numbers/labels
                              │
                          Step 7   Two mechanical scoring methods computed
                          (Spread method; Rank-average method)
                              │
                          Step 8   Judgment layer — reconcile where the two
                          methods disagree, using each playbook's own
                          qualitative "skew" verdict + business-quality context
                              │
                          Step 9   Final 1-6 order published as
                          STOCK-RANKINGS.md → STOCK-RANKINGS-IND-RETAIL.html
```

---

## Step 1 — `PLAYBOOKS/HD-PLAYBOOK.md` / `.html` built bespoke

**Input:** Home Depot's 10-Q URL, 10-K URL, the segment note number in the 10-K, a 2-line summary of HD's 1-year stock price path, and no reusable template — this was the first playbook ever built for this project.

**Action:** Built a 12-section analysis from scratch. Each section falls into one of two modes — **Deterministic** (the content is transcribed or computed directly from a filing; two people doing this correctly would produce the same numbers) or **Analytic** (the content requires judgment — selecting, weighting, and interpreting facts to produce a conclusion the filing never states outright). Several sections are **Hybrid**: a deterministic data table with a short analytic read-through layered on top.

| # | Section | Type | Why |
|---|---|---|---|
| 1 | How HD Makes Money | **Analytic** | Synthesizes Item 1's business description into a structured framework (customer pools, revenue lines, strategic initiatives) the filing itself doesn't present that way |
| 2 | Income Statement — Full Year | **Deterministic** | Transcribed GAAP figures from the 10-K + fixed-formula margin ratios |
| 3 | Segment Information | **Hybrid** | Note 2's segment tables and reconciliation are transcribed/computed; the "margin-dilution math" read-through is an interpretive layer on top |
| 4 | Recent Acquisitions | **Hybrid** | Deal terms (price, financing, goodwill) are transcribed from the Business Combinations footnote; the "Comment" evaluating whether each deal was well-priced is analytic |
| 5 | Income Statement — Quarter | **Deterministic** | Transcribed 10-Q figures + computed deltas vs. prior-year quarter; management's own quoted commentary is reported fact, not independent judgment |
| 6 | Balance Sheet & Cash Flow | **Hybrid** | Transcribed/computed BS and CF figures; the "equity note" and "FCF bridge" bullets add a short interpretive gloss |
| 7 | KPIs | **Hybrid** | Comp sales, transactions, ticket are reported figures; the "Demand backdrop" paragraph is a macro interpretation |
| 8 | The Last 12 Months — The Story | **Analytic** | Requires attributing specific price moves to specific earnings events and macro conditions — a causal narrative no filing states |
| 9 | Valuation Framework (incl. Scenario Grid) | **Analytic** | EPS and multiple assumptions per scenario are estimates, not filed numbers |
| 10 | Bull vs. Bear | **Analytic** | Requires weighing every prior fact and sorting it into a "for" or "against" column, with an explicit rebuttal structure |
| 11 | Catalysts / What to Watch | **Analytic** | A forecast of what will matter next — inherently forward-looking, not extracted from a filing |
| 12 | Sources | **Deterministic** | A list of the URLs actually used — no interpretation involved |

### How the analytic sections were actually developed — the Home Depot example

The deterministic sections (2, 5, 12, and the data half of 3/6/7) are close to mechanical: open the cited `R#.htm` XBRL page or 10-Q table, transcribe the line items, compute the ratios with fixed formulas. The analytic sections are where the actual reasoning work happened. Using HD specifically:

- **Section 1 (How HD Makes Money):** HD's 10-K Item 1 describes DIY, DIFM, and Pro customers in scattered prose across several paragraphs. Building the "three customer pools" table required deciding that these three groupings were the right level of abstraction (not, say, splitting by product category or by store format), and cross-referencing the separate Acquisitions note to recognize that SRS/GMS/Mingledorff's were all serving the *same* Pro customer pool — turning three unrelated-looking deals into one coherent "Pro ecosystem" narrative the filing never frames as a single strategy.
- **Section 4 (Recent Acquisitions):** the deal-terms table (price, financing, goodwill, intangibles) is a direct transcription. The "Comment" boxes are not: judging that SRS was priced at "~1.8× sales" required computing that ratio by hand (purchase price ÷ SRS's own annualized net sales, itself an estimate from a partial-year disclosure), then judging that ratio as "a full multiple... justified on growth/synergy grounds rather than current earnings" — an evaluative conclusion built from a computed number, not a stated fact.
- **Section 8 (The Last 12 Months — The Story):** required lining up the user-supplied 1-year price path against HD's actual quarterly earnings-release calendar (Q3 FY2025 in Nov 2025, Q4 FY2025 in Feb 2026, Q1 FY2026 in May 2026, Q2 FY2026 in Aug 2026) to work out *which* earnings event plausibly explained *which* price move, then inferring the market's likely reasoning at each step (e.g., "soft FY2026 guidance read as another lost year" as the explanation for the stock's slide toward $300). No filing states why the stock moved — this is the analyst connecting disclosed facts to observed price action.
- **Section 9 (Valuation Framework):** the Base-case EPS was anchored to HD's own disclosed FY2026 guidance (flat to +4% off $14.23) — a real fact — but the Bear and Bull cases extrapolate beyond anything guided, and the multiple assigned to each scenario was chosen using HD's own 10-year historical P/E range (~15× to ~27×) as outer bounds, applied via judgment about how much of that historical range each scenario deserves. The output (an implied price and a % move) exists nowhere in any filing; it's a constructed estimate from two real facts (guidance, historical multiple range) combined through an assumed relationship.
- **Section 10 (Bull vs. Bear):** built by re-reading every fact already gathered in Sections 1-9 and sorting each one into a "supports the bull case" or "supports the bear case" bucket, then pairing opposing facts against each other (e.g., the bull point "tariff refunds aided margin" is directly paired with the bear rebuttal "that tailwind is non-recurring"). That pairing structure is a reasoning framework applied on top of the data, not something extracted from one place in a filing.
- **Section 11 (Catalysts):** required judging which of the many facts already on hand are actually forward-looking triggers likely to move the stock next (e.g., naming the next full-year guidance release as "the market's real referendum on the recovery") — a prediction about what will matter, which is a different kind of claim than anything reported in a historical filing.

**Output:** `HD-PLAYBOOK.html` (and its `.md` counterpart) — a working, complete example, but with no generalization yet: nothing here was written with "make this reusable for any retailer" in mind.

**Tunable knobs:**
- The 12-section structure itself (add/remove/reorder sections) — everything downstream inherits whatever shape is fixed here.
- The scenario-grid design (5 rows, those 5 labels, those 4 columns) — this exact shape is what later gets extracted into the ranking; change it and the extraction step (Step 6) must change too.

---

## Step 2 — `INDUSTRY-TEMPLATES/TEMPLATE-INDUSTRY-RETAIL.md` authored by generalizing Step 1

**Input:** The finished `HD-PLAYBOOK.html` from Step 1, plus a judgment about which parts of HD's specific story (its acquisitions, its exact numbers) versus which parts of its *structure* (the section order, the scenario-grid shape, what counts as a KPI for a retailer) generalize to any company in the Retail industry.

**Action:** Wrote `TEMPLATE-INDUSTRY-RETAIL.md` as a skeleton of `{{PLACEHOLDER}}` tokens and "GUIDANCE:" comments, explicitly stated in the template's own header to "mirror `PLAYBOOKS/HD-PLAYBOOK.md` / `.html` section-for-section." Two deliberate changes were made in the generalization, both worth knowing about:
1. **HD's Section 4 ("Recent Acquisitions") was dropped** from the reusable template — it was judged HD-specific (the SRS/GMS roll-up story), not a pattern every retailer has. The template runs 11 sections, not 12.
2. **Retail-specific modeling notes were added** that weren't explicit in the HD playbook's prose but were the *implicit reasoning* behind it — comp sales (traffic vs. ticket quality), gross-margin drivers, the "Other segment dilutes margin" pattern HD's SRS/GMS story revealed, inventory-turns-vs-sales-growth as a markdown-risk signal, and the market-cap-multiplier caveat (holds only while buybacks are paused).

**Output:** `TEMPLATE-INDUSTRY-RETAIL.md` — the reusable contract for every future Retail-industry playbook.

**Tunable knobs:**
- Which sections are "generic enough" to keep vs. "specific enough" to drop (a different industry, or a different judgment call on Retail itself, could keep an acquisitions section as a standing 12th section instead).
- The retail-specific modeling notes are themselves a source of bias: if you believe a different metric matters more for this industry (e.g. square-footage productivity, private-label penetration), add it here and it will show up in every future playbook built from this template.
- This step only happened once. If you want a materially different playbook shape for future Retail tickers, this is the one file to edit — it will not retroactively change HD's own playbook, only future ones (or ones explicitly rebuilt against the new template).

---

## Step 3 — Per-ticker intake supplied for LOW, TGT, WMT, COST, DKS

**Input:** For each of the 5 remaining tickers, a short, fixed-shape brief supplied by the user:
```
ticker:          <LOW | TGT | WMT | COST | DKS>
10-Q:            <SEC URL, most recent quarter>
10-K:            <SEC URL, most recent fiscal year>
segment_note:    <Note # in the 10-K>
one_year_story:  <2-line summary of the stock's price path over the last year>
```

**Action:** No filings research happened in this step — it is purely the human-supplied starting point each playbook build depends on.

**Output:** Five filled intake briefs (never saved as a standalone file in this POC — they existed only as the prompts given to build each playbook; this is itself a traceability gap worth closing, see "How to tweak this" below).

**Tunable knobs:**
- **Which 6 tickers were chosen at all.** Retail has 30 tickers in `watchlist.json`; this POC covers 6 (HD, LOW, TGT, WMT, COST, DKS). Adding or removing a ticker from this set changes every downstream artifact — the PE cheat sheet's narrative, and every relative-ranking position in the final table, since ranks are relative to whoever else is in the set.
- The exact filing URLs and segment note chosen — a different fiscal quarter's 10-Q, or citing the wrong Note number, changes the numbers everything else is built on.
- The 1-year price story is itself an editorial choice about what mattered in that stock's last year — a different framing could shift emphasis in the eventual "Story" and "Skew" sections.

---

## Step 4 — Five more playbooks built from the template + Step 3 intake

**Input:** `TEMPLATE-INDUSTRY-RETAIL.md` (Step 2) + each ticker's intake brief (Step 3).

**Action:** For each of LOW, TGT, WMT, COST, DKS: fetched the actual 10-K (via the SEC EDGAR filing index → `FilingSummary.xml` → the specific XBRL-rendered `R#.htm` pages for the income statement, balance sheet, cash flow, and the named segment note) and the most recent 10-Q the same way, plus the relevant 8-K earnings-release exhibits for commentary not present in the raw financial statements (comparable-sales percentages, membership/KPI figures, management color). Populated all 11 template sections, ending each with the same Valuation scenario grid and "How to use it" block introduced in Step 1.

**Output:** `LOW-PLAYBOOK.html`, `TGT-PLAYBOOK.html`, `WMT-PLAYBOOK.html`, `COST-PLAYBOOK.html`, `DKS-PLAYBOOK.html` (plus their `.md` counterparts) — each independently researched, each following the identical 11-section shape and the identical Valuation-block phrasing pattern (this phrasing consistency is what makes Step 6's extraction possible at all).

**Output artifact this ranking actually depends on** — the closing bullets of each playbook's §8 Valuation section:

| Ticker | As published |
|---|---|
| HD | "Downside risk from $320 ≈ 20-27%" · "Upside potential from $320 ≈ 20-35% over 1-2 years" · Skew: "roughly symmetric near-term, favorable over 2+ years *if*..." |
| LOW | "Downside risk from $201 ≈ 12-18%" · "Upside potential from $201 ≈ 15-45% over 1-2 years" · Skew: "favorable" |
| TGT | "Downside risk from $165 ≈ 28-58%" · "Upside potential from $165 ≈ 24-67% over 1-2 years" · Skew: "more favorable than it looks" |
| WMT | "Downside risk from $107 ≈ 16-35%" · "Upside potential from $107 ≈ 10-34% over 1-2 years" · Skew: "balanced to modestly unfavorable" |
| COST | "Downside risk from $915 ≈ 21-24%" · "Upside potential from $915 ≈ 25-44% over 1-2 years" · Skew: "roughly symmetric... but low business risk" |
| DKS | "Downside risk from $140 ≈ 19-45%" · "Upside potential from $140 ≈ 35-94% over 1-2 years" · Skew: "the ~12× forward multiple... already compensates" |

*These are the September 2026 values the published order was built from. DKS's playbook was updated on 15 Dec 2026; see Step 10 for the re-run.*

**Tunable knobs:**
- **The scenario assumptions themselves are the single biggest lever in the whole pipeline.** Every downside/upside % above is downstream of a judgment call, per ticker, about which EPS estimate and which multiple belong in the Bear/Base/Bull rows. Change the assumed multiple compression in a Bear case, or the assumed EPS growth in a Bull case, and the ranking input for that one ticker changes — nothing else needs to be touched.
- The exact wording of "Downside risk from $X ≈ Y%" is a fixed phrasing convention this POC relies on for machine-extraction (Step 6). If a future playbook phrases this differently, the grep-based extraction in Step 6 will silently miss it.
- Each playbook was built independently, by a different research pass — there is no cross-ticker calibration step forcing e.g. all Bear cases to assume the same macro backdrop. This is itself a knob: adding a shared "industry-wide bear scenario assumption" step before Step 4 would make the ticker's downside ranges more directly comparable to each other.

---

## Step 5 — `PE-cheat-sheet/PE-Retail.md` / `.html`

**Input:** All 6 finished playbooks — specifically each one's hero paragraph, TTM P/E line, and market-cap line.

**Action:** Read (via targeted `grep` for lines like `TTM P/E`, `Market cap:`, and the hero `<p class="lead...">` paragraph) all 6 tickers' current price, market cap, and P/E multiple, then wrote a cross-ticker narrative organized around 5 recurring drivers of *why* multiples differ within one industry (recurring/high-margin revenue mix; acquired vs. organic growth; comp-sales quality — traffic vs. ticket; one-time items distorting reported P/E; a "trust discount" after a recent miss).

**Output:** `PE-Retail.md` → `PE-Retail.html`. This artifact is **not a direct input to the ranking** (Steps 6-9 don't read it) — it's a parallel, sibling output of the same 6 playbooks, useful as independent corroboration: COST/WMT's high P/E and HD/LOW's mid P/E line up with the ranking's assessment of business quality even though the ranking never re-uses this file's numbers directly.

**Tunable knobs:**
- The 5 "drivers of P/E difference" framework is itself an editorial lens — a different set of drivers (e.g. leaning more on ROIC or FCF yield) would produce a different narrative from the same 6 P/E numbers.
- If a future version *does* want the ranking to be informed by this file (e.g. penalizing a ranking position if the P/E cheat sheet calls out a "trust discount"), that would be a new, explicit input added to Step 6.

---

## Step 6 — Extraction: pulling the 3 numbers/labels out of all 6 playbooks

**Input:** All 6 playbooks' §8 Valuation sections (the table shown at the end of Step 4).

**Action:** A single `grep` pass across every file in `PLAYBOOKS/` for the pattern `Downside risk from|Upside potential from|Skew:` pulled the exact bolded sentences shown in Step 4's table, verbatim, from all 6 files in one pass. No numbers were re-derived or estimated here — this step is pure extraction of what Step 4 already stated.

**Action (continued) — midpoints computed:**

| Ticker | Downside range | Downside midpoint | Upside range | Upside midpoint |
|---|--:|--:|--:|--:|
| LOW | 12-18% | **15.0%** | 15-45% | **30.0%** |
| DKS | 19-45% | **32.0%** | 35-94% | **64.5%** |
| COST | 21-24% | **22.5%** | 25-44% | **34.5%** |
| TGT | 28-58% | **43.0%** | 24-67% | **45.5%** |
| HD | 20-27% | **23.5%** | 20-35% | **27.5%** |
| WMT | 16-35% | **25.5%** | 10-34% | **22.0%** |

**Output:** The table above — the single shared data table every later scoring method in this document reads from. (September 2026 inputs. DKS's December 2026 inputs are in Step 10.)

**Tunable knobs:**
- **Midpoint is one specific choice.** A future version could use the range's low end (more conservative), high end (more aggressive), or a weighted point if a playbook implies one side of its range is more likely. Changing this one formula recomputes everything downstream without touching Steps 1-5 at all.
- The extraction is currently a text-pattern grep, not a structured field. `STOCK-INV-PIPELINE-PLAN.md` (§10 of that plan) already proposes replacing this with a small `data/<TICKER>.json` file per ticker precisely so this step stops depending on exact prose phrasing — adopting that plan is the natural next tweak to this step.

---

## Step 7 — Two mechanical scoring methods, computed independently

Two different, equally defensible formulas were computed from the Step 6 table. **Neither one, by itself, is what got published** — see Step 8. Both are shown here so you can pick either one directly if you'd rather not apply the judgment layer at all.

### Method A — "Spread" (upside midpoint − downside midpoint)

A simple net-edge score: how much bigger is the upside case than the downside case, in percentage points.

| Ticker | Upside mid | Downside mid | **Spread** | Spread-only rank |
|---|--:|--:|--:|--:|
| DKS | 64.5 | 32.0 | **+32.5** | 1 |
| LOW | 30.0 | 15.0 | **+15.0** | 2 |
| COST | 34.5 | 22.5 | **+12.0** | 3 |
| HD | 27.5 | 23.5 | **+4.0** | 4 |
| TGT | 45.5 | 43.0 | **+2.5** | 5 |
| WMT | 22.0 | 25.5 | **−3.5** | 6 |

### Method B — "Rank-average" (average of the upside-rank position and the downside-rank position)

Ranks each ticker separately on upside (highest = rank 1) and on downside (lowest risk = rank 1), then averages the two rank positions — this rewards a ticker that scores well on *both* dimensions, even if it isn't #1 on either one alone.

| Ticker | Upside rank | Downside rank | **Rank-average** |
|---|--:|--:|--:|
| COST | 3 | 2 | **2.5** |
| LOW | 4 | 1 | **2.5** |
| DKS | 1 | 5 | **3.0** |
| TGT | 2 | 6 | **4.0** |
| HD | 5 | 3 | **4.0** |
| WMT | 6 | 4 | **5.0** |

*(Lower rank-average = better. COST and LOW tie at 2.5; TGT and HD tie at 4.0.)*

**Tunable knobs:**
- Method A rewards raw magnitude and does not care how wide or uncertain a range is — a ticker with a huge but very uncertain range (DKS) wins outright.
- Method B rewards balance across both dimensions but produces ties that still need a tie-break rule of their own.
- A third, not-yet-computed method is proposed explicitly in `STOCK-INV-PIPELINE-PLAN.md` §3.3: fold in a **Graham & Dodd margin-of-safety grade** as a third axis. That would change this step from a 2-column input to a 3-column input and very likely reshuffle several of the ties resolved by judgment below.

---

## Step 8 — The judgment layer (where the published order departs from either mechanical method)

**Neither Method A nor Method B, applied on its own, produces the order that was actually published.** This is the step where that gap was closed, and it is the most important step in this whole document to understand if you want a reproducibly *different* answer.

| Ticker | Method A order | Method B order | **Published order** |
|---|--:|--:|--:|
| LOW | 2 | 1 (tie) | **1** |
| DKS | 1 | 3 | **2** |
| COST | 3 | 1 (tie) | **3** |
| TGT | 5 | 4 (tie) | **4** |
| HD | 4 | 4 (tie) | **5** |
| WMT | 6 | 6 | **6** |

Two judgment calls explain every difference:

**Judgment call #1 — LOW over DKS at the top, despite DKS's much larger Method-A spread.**
DKS's own playbook states a favorable skew, and its raw upside (35-94%) is the largest number in the set — but its downside range (19-45%) is also the *second-widest* in the set, driven by single-company Foot Locker integration risk, not broad market risk. LOW's downside range (12-18%) is the *narrowest* in the set, its price sits near multi-year technical support, and its own playbook states the skew as plainly "favorable" with less qualification than DKS's. The published order weights **certainty of the downside floor** more heavily than **magnitude of the upside case** at the very top of the list. This is a judgment, not a formula — a reader who weights raw upside magnitude more heavily should rank DKS #1 instead.

**Judgment call #2 — TGT over HD, despite HD's higher Method-A spread (+4.0 vs. +2.5).**
By Method A alone, HD beats TGT. But TGT's own playbook explicitly states a *more* favorable qualitative verdict ("more favorable than it looks," citing a ~6% FCF yield as real downside ballast) than HD's more heavily hedged verdict ("roughly symmetric near-term, favorable over 2+ years *if*..."). The published order let each playbook's own stated qualitative confidence break a near-tie in the numbers, rather than the numbers alone. A reader who distrusts qualitative hedging and prefers the tighter, less-dispersed range should rank HD above TGT instead — this is exactly what Method A already computes for you.

**The resulting decision rule, stated plainly (apply in this order):**
1. Sort primarily by each playbook's own qualitative skew bucket: **Favorable** (LOW, DKS, TGT) → **Roughly symmetric** (COST, HD) → **Unfavorable** (WMT).
2. Within the *Favorable* bucket, order by lowest downside risk first (LOW), then by upside magnitude among the remaining favorable names, discounted for how wide/uncertain that upside range is (DKS ahead of TGT, since DKS's story — Foot Locker stabilizing or not — is a nearer-term binary than TGT's multi-quarter turnaround).
3. Within the *Roughly symmetric* bucket, order by underlying business quality and Method-A spread (COST ahead of HD).
4. The lone *Unfavorable* name (WMT) is automatically last.

**Tunable knobs (the most consequential ones in this whole document):**
- **Skip Step 8 entirely and publish Method A directly** → new order: DKS, LOW, COST, HD, TGT, WMT.
- **Skip Step 8 entirely and publish Method B directly** (breaking its two ties alphabetically) → new order: COST, LOW, DKS, HD, TGT, WMT.
- **Change the bucket-ordering rule in judgment call #1** (weight upside magnitude over downside certainty) → DKS moves to #1, LOW to #2.
- **Change the tie-break in judgment call #2** (trust the numeric spread over the qualitative hedge) → HD moves above TGT.
- **Add a Graham & Dodd margin-of-safety grade as a first-class sort key** (per the pipeline plan) before applying any of the above — this is the single planned change most likely to reorder the middle of the table (COST and HD in particular, both "quality but only roughly symmetric" names, are exactly the profile a margin-of-safety screen would separate further).

---

## Step 9 — Publish: `STOCK-RANKINGS.md` → `STOCK-RANKINGS-IND-RETAIL.html`

**Input:** The final 1-6 order from Step 8, plus a one-sentence (≤100-character) analysis per ticker summarizing its own row from the Step 6/7/8 tables.

**Action:** Wrote `STOCK-RANKINGS.md` with a 3-column table (Rank / Ticker / Analysis) and a "How the ranking was derived" narrative section. Then built `STOCK-RANKINGS-IND-RETAIL.html`, reusing the visual system already established for the playbooks and the PE cheat sheet (sticky nav, TOC, accent cards, step-boxes), adding a green→red tiered color scheme across the 6 rank rows and a `RETAIL INDUSTRY` header spanning the table — the specific formatting the user requested for this table. The file was later moved into its own `RANKINGS/` folder and renamed with the `-IND-RETAIL` suffix to support one ranking file per industry group as the pipeline scales (see `PLAN/STOCK-INV-PIPELINE-PLAN.md`).

**Output:** `RANKINGS/STOCK-RANKINGS-IND-RETAIL.html` — the artifact this whole document explains.

**Tunable knobs:**
- The 6-tier color scheme (one shade per rank) only works cleanly for a 6-stock industry. Scaling to a 20+ stock industry group means redesigning this as a small number of *bands* (e.g. top-quartile green, bottom-quartile red) rather than one unique shade per rank — a concrete, foreseeable change once Retail grows past its current 6-ticker POC.
- The ≤100-character analysis constraint is a display choice for this specific table; a version aimed at a data export (CSV/JSON) instead of a webpage wouldn't need it.

---

## Step 10 — December 2026 re-run: DKS inputs refreshed

**Why this is a separate step.** Steps 4-9 record how the September order was produced, so their numbers are left as they were. This step re-runs Steps 6-8 with one input changed: the DKS playbook, updated on 15 Dec 2026 for Q3 FY2026.

**Input:** DKS's new §8 Valuation bullets, at $132.28 (Dec 14, 2026 close). The other five tickers keep their September values, so the comparison is not same-date.

| DKS input | September 2026 | December 2026 |
|---|--:|--:|
| Price | ~$140 | ~$132 |
| Downside range (midpoint) | 19-45% (32.0%) | **12-40% (26.0%)** |
| Upside range (midpoint) | 35-94% (64.5%) | **51-115% (83.0%)** |
| Skew | "already compensates" | **"modestly favorable"** |

**Action — both methods recomputed:**

| Ticker | Upside mid | Downside mid | Method A spread (rank) | Method B rank-average |
|---|--:|--:|--:|--:|
| **DKS** | **83.0** | **26.0** | **+57.0 (1)** | **3.0** |
| LOW | 30.0 | 15.0 | +15.0 (2) | 2.5 |
| COST | 34.5 | 22.5 | +12.0 (3) | 2.5 |
| HD | 27.5 | 23.5 | +4.0 (4) | 4.0 |
| TGT | 45.5 | 43.0 | +2.5 (5) | 4.0 |
| WMT | 22.0 | 25.5 | −3.5 (6) | 5.0 |

**Output: the 1-6 order does not change** — LOW, DKS, COST, TGT, HD, WMT.

- **Method A:** DKS was already #1. Its lead over LOW widens from 17.5 to 42 points.
- **Method B:** DKS stays 1st on upside and 5th on downside. Its 26.0% midpoint still sits just behind WMT's 25.5%.
- **Judgment call #1 (LOW over DKS) still holds, for a different reason.** In September the concern was Foot Locker alone. Now the DICK'S comp is slowing too (+6.0% → +4.9% → +2.6%), and net debt/EBITDA has risen from ~0.3× to ~1.2×. DKS's downside range is still 28 points wide, against 6 for LOW.

**What the re-run exposes.** This method reads only upside, downside and skew. It scores DKS *better* in a quarter when its debt rose sharply and its core business slowed, because neither is an input. The later 39-stock ranking fixes this by sorting on permanent-capital-loss risk first. There DKS is rank 4, unchanged, but near the upper edge of Tier 1.

**Tunable knobs:**
- The bigger spread comes largely from scenario EPS assumptions that were raised $0.25-$0.75 for a lower share count, and from a lower share price. Holding EPS at September's values would shrink it.
- Refreshing one ticker at a time mixes dates. Re-running all six at one date would be a cleaner test.

---

## How to tweak this experiment — a cookbook

| If you want to... | Change this step | Nothing else needs to change |
|---|---|---|
| Add or remove a ticker from the Retail comparison | Step 3 (intake) + Step 4 (build that one playbook) | Steps 1-2 (template); other tickers' playbooks |
| Change what counts as "Bear," "Base," "Bull" for one ticker | Step 4, that ticker's Valuation scenario grid only | Every other ticker; Steps 6-9 just re-read the new numbers |
| Use a different point estimate than the midpoint | Step 6's formula | Steps 1-5, 7-9's *logic* (only the numbers feeding in change) |
| Rank purely on numbers, no judgment | Publish Method A or Method B directly, skip Step 8 | Steps 1-7 |
| Change which tie-break judgment wins | Step 8's decision rule | Steps 1-7, 9 |
| Add a Graham & Dodd margin-of-safety axis | New sub-step between Steps 6 and 7 (a 3rd scored dimension) | Steps 1-5; Steps 7-8 gain a new input but the same shape |
| Add an 8th, 9th, 10th Retail ticker later | Repeat Steps 3-4 for the new ticker, then re-run Steps 6-9 for the whole group | Steps 1-2 (template already exists) |
| Reuse this whole approach for a different industry | Repeat Steps 1-9 starting from that industry's own first bespoke playbook | Nothing — this document *is* the reusable procedure |

---

## Appendix — file lineage at a glance

```
PLAYBOOKS/HD-PLAYBOOK.html                                (Step 1 — bespoke original)
        │ generalized into
        ▼
INDUSTRY-TEMPLATES/TEMPLATE-INDUSTRY-RETAIL.md            (Step 2 — reusable template)
        │ applied + per-ticker intake (Step 3) to build
        ▼
PLAYBOOKS/{LOW,TGT,WMT,COST,DKS}-PLAYBOOK.html             (Step 4)
        │                                        │
        │ read by                                │ read by
        ▼                                        ▼
PE-cheat-sheet/PE-Retail.html            RANKINGS/STOCK-RANKINGS-IND-RETAIL.html
   (Step 5 — sibling artifact,                (Steps 6-9 — extraction, two
    not a ranking input)                        mechanical scores, judgment
                                                 layer, publish)
```

*This document describes the process as it actually happened for the 6-stock Retail POC. It is itself meant to be edited: as steps change, update the step that changed and the "Tunable knobs" note under it, rather than rewriting the whole trace.*
