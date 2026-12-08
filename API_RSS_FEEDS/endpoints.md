# Research Discovery Feeds and API Endpoints

This file transcribes the API, RSS and category entry points listed in the *Academic Research – Axion* PDF. They are starting points, not guarantees of current availability. Verify endpoint behaviour, terms, rate limits and response formats before building automated ingestion.

## arXiv

**OAI-PMH / API-style query listed in the source PDF**
```text
http://export.arxiv.org/api/query?search_query=cat:q-fin.*&sortBy=submittedDate&sortOrder=descending
```

**RSS feeds**
```text
https://rss.arxiv.org/rss/q-fin
https://rss.arxiv.org/rss/stat.ML+stat.ME+stat.CO
https://rss.arxiv.org/rss/math.OC+math.PR+math.NA
https://rss.arxiv.org/rss/cs.LG+cs.DB+cs.DS
```

**Category feeds used across the taxonomy**
- Mathematics: https://arxiv.org/list/math.NA/recent, https://arxiv.org/list/math.SP/recent, https://arxiv.org/list/math.CA/recent, https://arxiv.org/list/math.OC/recent, https://arxiv.org/list/math.PR/recent
- Statistics: https://arxiv.org/list/stat.ME/recent, https://arxiv.org/list/stat.CO/recent, https://arxiv.org/list/stat.ML/recent
- Quantitative finance: https://arxiv.org/list/q-fin.PR/recent, https://arxiv.org/list/q-fin.PM/recent, https://arxiv.org/list/q-fin.RM/recent, https://arxiv.org/list/q-fin.TR/recent, https://arxiv.org/list/q-fin.ST/recent, https://arxiv.org/list/q-fin.CP/recent, https://arxiv.org/list/q-fin.OC/recent
- Computer science and signal processing: https://arxiv.org/list/cs.DS/recent, https://arxiv.org/list/cs.MS/recent, https://arxiv.org/list/cs.SE/recent, https://arxiv.org/list/cs.DB/recent, https://arxiv.org/list/cs.DC/recent, https://arxiv.org/list/cs.LG/recent, https://arxiv.org/list/eess.SP/recent

## Semantic Scholar Academic Graph API

The source PDF lists this paper-search endpoint:
```text
https://api.semanticscholar.org/graph/v1/paper/search?query=quantitative+finance&fields=title,abstract,year,citationCount,openAccessPdf
```
Check current API documentation for authentication requirements, supported fields and rate limits before using it.

## RePEc / IDEAS JEL classifications

```text
https://ideas.repec.org/j/C.html
https://ideas.repec.org/j/E.html
https://ideas.repec.org/j/G.html
https://ideas.repec.org/j/K.html
```

The source PDF associates these broad JEL groupings with mathematical and quantitative methods, macroeconomics and monetary economics, financial economics, and law/economics respectively. The PDF also references specific JEL pages including C11, C12, C22, C53, G12 and L16.

## Institutional RSS feeds

```text
https://www.nber.org/rss/new.xml
https://www.federalreserve.gov/feeds/feds.xml
https://www.federalreserve.gov/feeds/feds_notes.xml
https://www.bis.org/doclist/wppubls.rss
https://www.imf.org/en/Publications/RSS?language=eng&series=Working%20Papers
https://cepr.org/rss/discussion-papers
```

## Search query examples from the source map

Queries are reproduced as discovery prompts, not validated search strategies. Refine them as needed.

| Subfield | Example search terms |
|---|---|
| Numerical mathematics | "numerical analysis" "floating point" OR "finite difference" |
| Linear algebra | "randomized linear algebra" OR "matrix decomposition" "covariance" |
| Calculus | "stochastic calculus" OR "automatic differentiation" |
| Mathematical optimisation | "convex optimization" "portfolio" OR "interior point" |
| Probability | "heavy-tailed distributions" OR "martingale" "levy processes" |
| Statistical inference | "multiple hypothesis testing" "false discovery rate" "finance" |
| Bayesian statistics | "Bayesian inference" "structural VAR" OR "state space" |
| Sampling | "sequential monte carlo" OR "block bootstrap" "time series" |
| Asset pricing | "stochastic discount factor" OR "no-arbitrage pricing" |
| Portfolio mathematics | "hierarchical risk parity" OR "mean-variance" "estimation error" |
| Factor models | "cross-section of expected returns" "factor zoo" |
| Financial risk | "expected shortfall" OR "systemic risk" "tail dependence" |
| Trend | "time-series momentum" "moving average" "trend following" |
| Momentum | "cross-sectional momentum" "momentum crashes" "relative strength" |
| Volume | "order flow" "VPIN" |
| Volatility | "realized volatility" "GARCH" OR "rough volatility" |
| Time-series forecasting | "nowcasting" OR "state space" "time series forecasting" |
| Regime analysis | "Markov switching" "cointegration" "structural breaks" |
| Filtering | "Kalman filter" OR "particle filter" "financial time series" |
| Change points | "online changepoint detection" "non-stationary" "regime shift" |
| Supervised learning | "empirical asset pricing via machine learning" "gradient boosting" |
| Clustering | "spectral clustering" OR "autoencoders" "asset returns" |
| Anomaly detection | "market manipulation" OR "anomaly detection" "limit order book" |
| Representation learning | "fractional differentiation" OR "signature transform" "financial time series" |

