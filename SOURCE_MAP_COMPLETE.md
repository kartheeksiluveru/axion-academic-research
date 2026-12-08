# Complete Transfer: Academic Research – Axion

> **Provenance:** This file completes the transfer of the user-provided 14-page PDF, *Academic Research – Axion*. The source map's repository descriptions, subfield-to-source routing, arXiv category codes, JEL references, and example search queries are transcribed and organized below. Minor formatting and line-wrap repairs have been made for readability; search expressions are preserved in substance. This file documents a discovery plan, not a set of already-collected papers.

## 1. Source routing overview — 10 sources

| Source | Focus stated in the PDF | Base URL |
|---|---|---|
| arXiv | Mathematics, statistics, machine learning, computer science and quantitative finance (including q-fin, stat, cs and math) | https://arxiv.org |
| SSRN | Financial economics, asset pricing, market microstructure and corporate law | https://www.ssrn.com |
| RePEc / IDEAS | Econometrics, macroeconomics, monetary theory and JEL-indexed papers | https://ideas.repec.org |
| Google Scholar | Cross-disciplinary citation graphs, foundational textbooks and canonical papers | https://scholar.google.com |
| Semantic Scholar | AI-indexed CS/ML papers; API-assisted citation and abstract ingestion | https://www.semanticscholar.org |
| NBER | US and global macroeconomics, asset pricing, monetary and fiscal policy working papers | https://www.nber.org/papers |
| CEPR | European and international macroeconomics, financial regulation and banking policy | https://cepr.org/publications/dp |
| Federal Reserve | FEDS Notes, Finance and Economics Discussion Series, and regional Fed research | https://www.federalreserve.gov/econres.htm |
| IMF | Global financial stability (including GFSR), sovereign debt, fiscal policy and FX regimes | https://www.imf.org/en/Publications/WP |
| BIS | Central banking, market liquidity, systemic risk, payment and trading infrastructure | https://www.bis.org/papers |

## 2. Complete subfield routing — all 48 subfields

The source list below follows the PDF's primary-source suggestions. Search queries are discovery prompts from the PDF, not validated Boolean syntax for every search engine. A blank feed means the PDF supplied a query but no dedicated feed URL.

### Category 1 — Mathematics
**Priority 1: Mathematical Foundation**

| Subfield | Primary sources in PDF | Feed / JEL reference | Example search query in PDF |
|---|---|---|---|
| Numerical mathematics | arXiv (math.NA), Google Scholar, Semantic Scholar | https://arxiv.org/list/math.NA/recent | `"numerical analysis" "floating point" OR "finite difference" site:arxiv.org` |
| Linear algebra | arXiv (math.NA, math.SP), Semantic Scholar, Google Scholar | https://arxiv.org/list/math.SP/recent | `"randomized linear algebra" OR "matrix decomposition" "covariance" site:semanticscholar.org` |
| Calculus | arXiv (math.CA, math.OC), Google Scholar | https://arxiv.org/list/math.CA/recent | `"stochastic calculus" OR "automatic differentiation" "mallavin" site:arxiv.org` |
| Mathematical optimisation | arXiv (math.OC), Semantic Scholar, Google Scholar | https://arxiv.org/list/math.OC/recent | `"convex optimization" "portfolio" OR "interior point" site:arxiv.org` |

### Category 2 — Probability and Statistics
**Priority 1: Mathematical Foundation**

| Subfield | Primary sources in PDF | Feed / JEL reference | Example search query in PDF |
|---|---|---|---|
| Probability theory and distributions | arXiv (math.PR), Google Scholar | https://arxiv.org/list/math.PR/recent | `"heavy-tailed distributions" OR "martingale" "levy processes" site:arxiv.org` |
| Statistical inference and hypothesis testing | arXiv (stat.ME, stat.TH), RePEc / IDEAS (JEL:C12), NBER | https://arxiv.org/list/stat.ME/recent; https://ideas.repec.org/j/C12.html | `"multiple hypothesis testing" "false discovery rate" "finance" site:nber.org` |
| Bayesian statistics | arXiv (stat.ME, stat.CO), RePEc / IDEAS (JEL:C11), Federal Reserve | https://arxiv.org/list/stat.CO/recent; https://ideas.repec.org/j/C11.html | `"Bayesian inference" "structural VAR" OR "state space" site:federalreserve.gov` |
| Sampling and resampling methods | arXiv (stat.CO, q-fin.CP), Google Scholar | https://arxiv.org/list/q-fin.CP/recent | `"sequential monte carlo" OR "block bootstrap" "time series" site:arxiv.org` |

### Category 3 — Financial Markets and Instruments
**Priority 3: Domain Knowledge**

| Subfield | Primary sources in PDF | Feed / JEL reference | Example search query in PDF |
|---|---|---|---|
| Equity markets | SSRN, NBER, CEPR, Google Scholar | — | `"equity risk premium" "price discovery" "institutional ownership" site:nber.org` |
| Derivatives and options | arXiv (q-fin.PR), SSRN, BIS | https://arxiv.org/list/q-fin.PR/recent | `"implied volatility surface" "variance risk premium" "0DTE" site:ssrn.com` |
| Fixed income and bonds | Federal Reserve, BIS, NBER, CEPR | — | `"term structure of interest rates" "Treasury market liquidity" site:federalreserve.gov` |
| Commodities and foreign exchange | BIS, IMF, NBER, CEPR | — | `"covered interest parity" "exchange rate disconnect" "commodity" site:bis.org` |

### Category 4 — Economics and Macroeconomics
**Priority 3: Domain Knowledge**

| Subfield | Primary sources in PDF | Feed / JEL reference | Example search query in PDF |
|---|---|---|---|
| Macroeconomic indicators | NBER, CEPR, IMF, Federal Reserve | — | `"business cycle" "inflation expectations" "leading indicators" site:nber.org` |
| Monetary policy and interest rates | Federal Reserve, BIS, CEPR, NBER | — | `"monetary policy transmission" "FOMC" "quantitative tightening" site:federalreserve.gov` |
| Fiscal policy and government economics | IMF, NBER, CEPR, BIS | — | `"fiscal multiplier" "sovereign debt sustainability" site:imf.org` |
| Industry and sector economics | NBER, CEPR, RePEc / IDEAS (JEL:L16) | https://ideas.repec.org/j/L16.html | `"production networks" "input-output" "sectoral shocks" site:cepr.org` |

### Category 5 — Quantitative Finance
**Priority 1: Mathematical Foundation**

| Subfield | Primary sources in PDF | Feed / JEL reference | Example search query in PDF |
|---|---|---|---|
| Asset pricing and valuation models | arXiv (q-fin.PR, q-fin.MF), SSRN (FEN), NBER (Asset Pricing) | https://arxiv.org/list/q-fin.PR/recent | `"stochastic discount factor" OR "no-arbitrage pricing" site:ssrn.com` |
| Portfolio mathematics | arXiv (q-fin.PM), SSRN, Google Scholar | https://arxiv.org/list/q-fin.PM/recent | `"hierarchical risk parity" OR "mean-variance" "estimation error" site:ssrn.com` |
| Factor models | SSRN, NBER, RePEc / IDEAS (JEL:G12) | https://ideas.repec.org/j/G12.html | `"cross-section of expected returns" "factor zoo" site:nber.org` |
| Financial risk modelling | arXiv (q-fin.RM), BIS, Federal Reserve | https://arxiv.org/list/q-fin.RM/recent | `"expected shortfall" OR "systemic risk" "tail dependence" site:bis.org` |

### Category 6 — Technical Analysis and Market Indicators
**Priority 1: Mathematical Foundation**

| Subfield | Primary sources in PDF | Feed / JEL reference | Example search query in PDF |
|---|---|---|---|
| Trend indicators | SSRN, arXiv (q-fin.TR, q-fin.ST), Google Scholar | https://arxiv.org/list/q-fin.TR/recent | `"time-series momentum" "moving average" "trend following" site:ssrn.com` |
| Momentum indicators | SSRN, NBER, Google Scholar | — | `"cross-sectional momentum" "momentum crashes" "relative strength" site:ssrn.com` |
| Volume indicators | SSRN, arXiv (q-fin.TR), RePEc / IDEAS | — | `"order flow" "volume-synchronized probability of informed trading" "VPIN" site:ssrn.com` |
| Volatility indicators | arXiv (q-fin.ST), NBER, BIS | https://arxiv.org/list/q-fin.ST/recent | `"realized volatility" "GARCH" OR "rough volatility" site:arxiv.org` |

### Category 7 — Time-Series Analysis and Signal Processing
**Priority 1: Mathematical Foundation**

| Subfield | Primary sources in PDF | Feed / JEL reference | Example search query in PDF |
|---|---|---|---|
| Time-series decomposition and forecasting | arXiv (stat.AP, cs.LG), RePEc / IDEAS (JEL:C53), Federal Reserve | https://ideas.repec.org/j/C53.html | `"nowcasting" OR "state space" "time series forecasting" site:federalreserve.gov` |
| Stationarity and regime analysis | RePEc / IDEAS (JEL:C22), NBER, Federal Reserve | https://ideas.repec.org/j/C22.html | `"Markov switching" "cointegration" "structural breaks" site:nber.org` |
| Signal filtering and smoothing | arXiv (eess.SP, stat.ME), Semantic Scholar, Google Scholar | https://arxiv.org/list/eess.SP/recent | `"Kalman filter" OR "particle filter" "financial time series" site:semanticscholar.org` |
| Change-point detection | arXiv (stat.ME, cs.LG), Semantic Scholar, Google Scholar | — | `"online changepoint detection" "non-stationary" "regime shift" site:arxiv.org` |

### Category 8 — Machine Learning and Pattern Recognition
**Priority 1: Mathematical Foundation**

| Subfield | Primary sources in PDF | Feed / JEL reference | Example search query in PDF |
|---|---|---|---|
| Supervised learning | arXiv (cs.LG, stat.ML), Semantic Scholar, SSRN | https://arxiv.org/list/stat.ML/recent | `"empirical asset pricing via machine learning" "gradient boosting" site:ssrn.com` |
| Unsupervised learning and clustering | arXiv (cs.LG, q-fin.ST), Semantic Scholar | https://arxiv.org/list/cs.LG/recent | `"spectral clustering" OR "autoencoders" "asset returns" site:arxiv.org` |
| Anomaly detection | arXiv (cs.LG, q-fin.TR), Semantic Scholar, BIS | — | `"market manipulation" OR "anomaly detection" "limit order book" site:semanticscholar.org` |
| Feature engineering and representation learning | arXiv (cs.LG, q-fin.CP), Semantic Scholar | — | `"fractional differentiation" OR "signature transform" "financial time series" site:arxiv.org` |

### Category 9 — Computer Science and Software Engineering
**Priority 2: Computational Foundation**

| Subfield | Primary sources in PDF | Feed / JEL reference | Example search query in PDF |
|---|---|---|---|
| Algorithms and data structures | arXiv (cs.DS), Semantic Scholar, Google Scholar | https://arxiv.org/list/cs.DS/recent | `"streaming algorithms" OR "lock-free" "order book" site:semanticscholar.org` |
| Numerical computing libraries | arXiv (cs.MS, cs.DC), Semantic Scholar | https://arxiv.org/list/cs.MS/recent | `"GPU acceleration" "SIMD" "quantitative finance" site:semanticscholar.org` |
| APIs and software integration | arXiv (cs.SE, cs.DC), Semantic Scholar | https://arxiv.org/list/cs.SE/recent | `"low-latency" "FIX protocol" OR "microservices" "trading" site:semanticscholar.org` |
| Testing, debugging and version control | arXiv (cs.SE), SSRN | — | `"backtest overfitting" "combinatorial purged cross-validation" site:ssrn.com` |

### Category 10 — Data Engineering and Infrastructure
**Priority 2: Computational Foundation**

| Subfield | Primary sources in PDF | Feed / JEL reference | Example search query in PDF |
|---|---|---|---|
| Data ingestion and extraction | arXiv (cs.DB, cs.CL), Semantic Scholar | https://arxiv.org/list/cs.DB/recent | `"financial NLP" OR "SEC filing extraction" "LLM" site:semanticscholar.org` |
| Databases and data storage | arXiv (cs.DB), Semantic Scholar, Google Scholar | — | `"columnar storage" "time-series database" "tick data" site:arxiv.org` |
| Streaming and scheduled processing | arXiv (cs.DC, cs.DB), Semantic Scholar | https://arxiv.org/list/cs.DC/recent | `"stream processing" "out-of-order events" "watermarking" site:semanticscholar.org` |
| Data quality and validation | arXiv (cs.DB), SSRN, BIS | — | `"survivorship bias" OR "look-ahead bias" "point-in-time" "financial data" site:ssrn.com` |

### Category 11 — Market Microstructure and Trading Systems
**Priority 3: Domain Knowledge**

| Subfield | Primary sources in PDF | Feed / JEL reference | Example search query in PDF |
|---|---|---|---|
| Order books and market depth | arXiv (q-fin.TR), SSRN, BIS | — | `"limit order book" "queue position" "order book imbalance" site:arxiv.org` |
| Liquidity and bid-ask spreads | SSRN, BIS, Federal Reserve, NBER | — | `"bid-ask spread" "market liquidity" "adverse selection" site:ssrn.com` |
| Order execution and slippage | arXiv (q-fin.TR, q-fin.OC), SSRN | — | `"optimal execution" "Almgren-Chriss" "VWAP" OR "TWAP" site:arxiv.org` |
| Market impact and transaction costs | arXiv (q-fin.TR), SSRN, NBER | — | `"square-root law of market impact" "metaorders" "implementation shortfall" site:arxiv.org` |

### Category 12 — Financial Law, Regulation and Governance
**Priority 3: Domain Knowledge**

| Subfield | Primary sources in PDF | Feed / JEL reference | Example search query in PDF |
|---|---|---|---|
| Securities and exchange regulations | SSRN (LSN), Federal Reserve, BIS, CEPR | — | `"Reg NMS" OR "MiFID II" "market structure regulation" site:ssrn.com` |
| Corporate disclosures and reporting | SSRN, NBER, Google Scholar | — | `"mandatory disclosure" "EDGAR" "accounting quality" site:ssrn.com` |
| Compliance and market conduct | BIS, IMF, SSRN, CEPR | — | `"algorithmic trading" "spoofing" "market abuse" "surveillance" site:bis.org` |
| Financial data licensing and governance | BIS, IMF, SSRN | — | `"alternative data" "data governance" "open finance" "privacy" site:bis.org` |

## 3. Copyable API, RSS and classification endpoints

### arXiv query endpoint and RSS feeds

The PDF labels this group as arXiv OAI-PMH / API and RSS ingestion endpoints.

```text
http://export.arxiv.org/api/query?search_query=cat:q-fin.*&sortBy=submittedDate&sortOrder=descending
https://rss.arxiv.org/rss/q-fin
https://rss.arxiv.org/rss/stat.ML+stat.ME+stat.CO
https://rss.arxiv.org/rss/math.OC+math.PR+math.NA
https://rss.arxiv.org/rss/cs.LG+cs.DB+cs.DS
```

### Semantic Scholar Academic Graph API

```text
https://api.semanticscholar.org/graph/v1/paper/search?query=quantitative+finance&fields=title,abstract,year,citationCount,openAccessPdf
```

### RePEc / IDEAS broad JEL pages

```text
https://ideas.repec.org/j/C.html
https://ideas.repec.org/j/E.html
https://ideas.repec.org/j/G.html
https://ideas.repec.org/j/K.html
```

The PDF describes these respectively as mathematical and quantitative methods; macroeconomics and monetary economics; financial economics; and law and economics. It also points to specific JEL pages C11, C12, C22, C53, G12 and L16 in the subfield map above.

### Institutional RSS feeds

```text
https://www.nber.org/rss/new.xml
https://www.federalreserve.gov/feeds/feds.xml
https://www.federalreserve.gov/feeds/feds_notes.xml
https://www.bis.org/doclist/wppubls.rss
https://www.imf.org/en/Publications/RSS?language=eng&series=Working%20Papers
https://cepr.org/rss/discussion-papers
```

## 4. Priority map

- **Priority 1 — Mathematical Foundation:** Categories 1, 2, 5, 6, 7 and 8.
- **Priority 2 — Computational Foundation:** Categories 9 and 10.
- **Priority 3 — Domain Knowledge:** Categories 3, 4, 11 and 12.

## 5. Transfer notes and verification cautions

1. This is a structured transfer of the PDF's research map. It is not evidence that every listed search query returns high-quality results.
2. The PDF uses a mixture of source types: preprint repositories, working-paper series, scholarly search engines and institutional publishers. They should not be treated as interchangeable.
3. The PDF's endpoint list should be tested before automation. APIs, RSS paths, parameters, authentication and rate limits can change.
4. The arXiv URL using `cat:q-fin.*` and the multi-category RSS URLs are copied as supplied; confirm current API/feed syntax before relying on them in production.
5. The PDF's query spelling `"mallavin"` is retained in the calculus example as supplied; check whether the intended term was `"Malliavin"` when running searches.
6. The source map is a collection plan. It does not include the full texts, complete bibliographic records or substantive analyses of the papers it recommends finding.
7. The source PDF presents a three-priority structure. The repository's paper-analysis template and review workflow are additional curator-authored material, not text from the PDF.
