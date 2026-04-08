# Contributing to Awesome Macro Indicators

## Most Valuable Contributions

- **FRED series ID updates** — Series are occasionally renamed or discontinued. If a series ID returns 404, open an issue or PR with the replacement.
- **New indicator sections** — Non-US macro equivalents (ECB, BOJ, PBOC, RBA). Open an issue first to discuss scope.
- **Historical threshold updates** — Many thresholds (e.g., "VIX > 40 = fear") are based on historical data. As more data accumulates, averages change. Contributions with updated empirical context are welcome.
- **BLS data parsing scripts** — BLS press release PDFs are notoriously hard to parse programmatically. Working scripts are high-value contributions.
- **Visualization improvements** — Better chart code for yield curves, recession shading, or inflation breakdown.

## What We Do Not Accept

- Market timing signals ("when X indicator does Y, buy Z") — this list is about understanding macro context, not market timing
- Political commentary on economic policy
- Indicators with no public data source (must be accessible via free API or official release)
- Predictions or forecasts presented as fact

## Data Accuracy Standards

Macro data is frequently revised. All contributions must:
1. Specify whether they use real-time (first-release) or revised data
2. Note the data release lag (how old is the most recent observation?)
3. For code examples: verify the FRED series ID is still active

## Code Standards

- Python 3.10+
- `fredapi`, `pandas`, `matplotlib` as primary dependencies
- All API keys must use environment variables (never hardcoded)
- Example outputs must be reproducible (note the approximate date the example was generated)

## Pull Request Process

1. Fork and create a descriptive branch
2. Test all code examples against the live FRED API
3. For new indicator sections, include at least one historical context note (what does this indicator historically predict?)
