# Thematic ETF Strategy: European Football Clubs

A factor-based portfolio strategy modelling a thematic ETF across 6 European football clubs. Built as a structured asset management exercise applying ETF construction methodology, multi-factor scoring, and scenario/sensitivity analysis.

---

## Overview

The strategy constructs a thematic ETF providing exposure to the European professional football sector. Holdings are classified into three investment sleeves — **Growth**, **Stable**, and **Turnaround** — each targeting a distinct risk-return profile. Portfolio weights are determined through a composite scoring model, then adjusted for sleeve-level allocation targets and a single-holding cap.

**Universe:** Manchester United · Bayern Munich · FC Barcelona · Juventus FC · Real Madrid CF · Manchester City  
**Base Currency:** EUR (€)  
**Data Sources:** Deloitte Football Money League 2023 · Forbes · Club Annual Reports · UEFA

---

## Investment Sleeves

| Sleeve | Target Allocation | Clubs | Thesis |
|---|---|---|---|
| Growth | 40% | Real Madrid CF, Manchester City | Long-term revenue expansion, international monetization, strong brand growth |
| Stable | 35% | Bayern Munich, Manchester United | Consistent operating performance, lower leverage, diversified income |
| Turnaround | 25% | FC Barcelona, Juventus FC | Recovery potential from margin improvement and debt reduction |

---

## Methodology

### 1. Financial Data
FY2022/23 financials compiled per club: total revenue, operating margin, net debt, and commercial / broadcast / matchday revenue breakdown.

### 2. Composite Scoring Model (out of 100)
Each club is scored across 9 factors, grouped into 5 weighted categories:

| Category | Weight | Factors |
|---|---|---|
| Growth Metrics | 30% | Revenue growth, commercial growth, brand expansion |
| Financial Stability | 25% | Operating margin, revenue stability |
| Balance Sheet | 20% | Leverage score, debt trend |
| Commercial Strength | 15% | Commercial revenue %, brand score |
| Risk Adjustment | 10% | Composite risk rating |

### 3. ETF Construction
- **Step 1:** Revenue-weighted baseline (each club weighted by share of universe revenue)
- **Step 2:** Score adjustment — composite score applied as a multiplier; turnaround clubs receive a 15% risk discount
- **Step 3:** Sleeve constraints applied — raw weights scaled to meet sleeve targets (Growth 40% / Stable 35% / Turnaround 25%)
- **Step 4:** 25% single-holding cap enforced

### 4. Scenario Analysis
Bull, base, and bear cases modelled across revenue growth, operating margins, commercial revenue, and broadcast revenue. Projected revenue and operating profit calculated per club per scenario.

### 5. Sensitivity Analysis
Isolated variable sensitivities: Revenue ±10%, Operating Margin ±5pp, Net Debt ±20%. Impact on composite score and indicative ETF weight reallocation quantified per club.

---

## Final Allocation

| Club | Sleeve | Final Weight | Composite Score |
|---|---|---|---|
| Real Madrid CF | Growth | 22.9% | 93.1 |
| Bayern Munich | Stable | 22.6% | 87.3 |
| FC Barcelona | Turnaround | 18.3% | 62.0 |
| Manchester City | Growth | 17.1% | 80.9 |
| Manchester United | Stable | 12.4% | 62.8 |
| Juventus FC | Turnaround | 6.7% | 45.6 |

---

## Workbook Structure

| Tab | Contents |
|---|---|
| Executive Summary | ETF overview, sleeve breakdown, final allocation, key risks |
| Financial Data | FY22/23 financials for all 6 clubs with source citations |
| Club Classification | Sleeve assignment rationale, strengths, and risks per club |
| Scoring Model | Raw input scores, weighting structure, sub-scores, composite scores |
| ETF Construction | Step-by-step weight derivation with live Excel formulas |
| Final Portfolio | Clean allocation summary with investment thesis per holding |
| Scenario Analysis | Bull / base / bear projections for revenue and operating profit |
| Sensitivity Analysis | Variable sensitivity tables (revenue, margin, debt) |
| Dashboard | Charts: allocation, scores, revenue breakdown, debt comparison |

---

## Key Risks

- **Liquidity Risk** — Limited tradability for several clubs; thin price discovery
- **Regulatory Risk** — UEFA FFP / Profitability & Sustainability Rules constrain club investment
- **Sporting Risk** — CL non-qualification materially reduces broadcast revenue
- **FX Risk** — GBP/EUR cross-currency exposure for EUR-denominated ETF
- **Concentration Risk** — Small investable universe amplifies idiosyncratic event risk
