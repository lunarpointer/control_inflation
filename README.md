# Can the Fed Control Inflation and Maintain Full Employment?

An interactive, single-file JavaScript data story evaluating 25 years of U.S. monetary policy to answer the core analytical question:

> **"Has the FED been able to fulfill the mandate given to it by Congress?"**

## Live Presentation & Repository

* **GitHub Repository:** [github.com/lunarpointer/control_inflation](https://github.com/lunarpointer/control_inflation)
* **Live Monthly Presentation (299 Months, Oct 2001 – Sep 2026):** [lunarpointer.github.io/control_inflation/fed-v2.html](https://lunarpointer.github.io/control_inflation/fed-v2.html)
* **Live Annual Overview Presentation (2001 – 2026):** [lunarpointer.github.io/control_inflation/fed.html](https://lunarpointer.github.io/control_inflation/fed.html)

*(Note: Ensure **Settings → Pages** is set to **Deploy from a branch** using `main` and `/ (root)` for the live links above to load.)*

## Repository Files

* **`fed-v2.html`** — Primary 6-slide interactive presentation built on 299 aligned monthly observations from BLS and FRED (October 2001 – September 2026).
* **`fed.html`** — Annual summary version of the 6-slide presentation (2001 – 2026).
* **`README.md`** — Project documentation, methodology, and data source guide.

## Project Overview

Congress tasked the Federal Reserve with a **dual mandate**: maintaining **price stability** (~2.0% annual CPI inflation) and **maximum employment** (~4.5% natural unemployment benchmark). This 6-slide interactive web presentation pairs 299 monthly macroeconomic observations (**October 2001 – September 2026**) with curated explainer videos to trace how the Fed's primary policy lever—the Federal Funds Rate—performs across major economic shocks.

### Key Findings (Oct 2001 – Sep 2026)

Defining the Dual Mandate comfort zone as **CPI YoY between 1.0% and 3.0%** and **Unemployment ≤ 4.5%**:

* **Both Targets Met Simultaneously:** `64 / 299 months` (**21.4%**)
* **One Target Met:** `152 / 299 months` (**50.8%** — 112 inflation-only, 40 employment-only)
* **Neither Target Met (Shock Periods):** `83 / 299 months` (**27.8%**)
* **Key Extremes:** Fed Funds Rate peaked at **5.33%** (Aug 2023); CPI YoY peaked at **8.98%** (Jun 2022); Unemployment peaked at **10.0%** post-GFC (Oct 2009) and **14.8%** during COVID-19 (Apr 2020), before hitting a 50-year low of **3.4%** (Apr 2023).

## Slide-by-Slide Storyline

1. **The Congressional Mandate & Story Focus:** Frames the core question, benchmarks, and visual/storytelling framework.
2. **The Policy Lever (Fed Funds Rate):** Plots 25 years of the Effective Federal Funds Rate with NBER recession shading, paired with *The Wall Street Journal* explainer video.
3. **Price Stability (CPI Inflation):** Tracks 12-month CPI YoY % against the 2% target line.
4. **Full Employment (Unemployment Rate):** Tracks the U-3 unemployment rate against the 4.5% benchmark.
5. **The Trade-Off & Policy Lag (Phillips Curve):** Maps all 299 monthly observations across three macroeconomic regimes, paired with *The Economist* explainer video.
6. **Final Verdict (Mandate Scorecard):** Summarizes the 25-year performance with KPI callouts and a monthly breakdown chart.

## Data Sources

All series are sourced from official U.S. government and Federal Reserve databases (299 aligned monthly observations from October 2001 to September 2026; October 2025 is omitted where BLS readings were unavailable):

* **Effective Federal Funds Rate (`FEDFUNDS`):** Board of Governors of the Federal Reserve System via [FRED](https://fred.stlouisfed.org/series/FEDFUNDS)
* **Consumer Price Index (`CPIAUCSL`):** U.S. Bureau of Labor Statistics (converted to exact 12-month Year-over-Year % change) via [FRED](https://fred.stlouisfed.org/series/CPIAUCSL)
* **Unemployment Rate (`UNRATE`):** U.S. Bureau of Labor Statistics (seasonally adjusted) via [FRED](https://fred.stlouisfed.org/series/UNRATE)

## Supporting Video Resources

* **Fed Funds Rate Mechanics:** [How the Fed Steers Interest Rates to Guide the Entire Economy — The Wall Street Journal](https://www.youtube.com/watch?v=AkMsMDk_brU) (5:19)
* **Inflation vs. Unemployment Trade-Off:** [How does raising interest rates control inflation? — The Economist](https://www.youtube.com/watch?v=R8VBRCs2jTU) (8:14)
* **Macroeconomic Primer:** [Monetary Policy and the Federal Reserve: Crash Course Economics #10 — CrashCourse](https://www.youtube.com/watch?v=1dq7mMort9o) (9:25)

## Tech Stack & Design Standards

* **Architecture:** Single, self-contained HTML/CSS/JavaScript files (`fed-v2.html` and `fed.html`) with embedded JSON data for instant, zero-dependency loading.
* **Visualization Library:** [Plotly.js](https://plotly.com/javascript/) (loaded via CDN) with interactive hover tooltips, responsive layouts, and keyboard navigation (`←` / `→`).
* **Color Encoding:** Locked theme across all slides — **Navy (`#1B365D`)** for Fed Funds Rate, **Crimson (`#C8102E`)** for CPI Inflation, and **Teal (`#008080`)** for Unemployment Rate.
