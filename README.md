# Awesome Macro Indicators [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A practical guide to U.S. macroeconomic indicators — FRED API automation, yield curve analysis, inflation data, and Python tools for building a macro-aware investment process.

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
![Last Updated](https://img.shields.io/badge/Updated-2026--04-green)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

**Why this list exists**: In 2025–2026, with tariff impacts, Fed policy normalization, and inflation still debated, macro data has become more relevant to individual investors than at any point in recent memory. Yet FRED has 800,000+ series and BLS data is notoriously hard to parse. This list provides curated indicator references, Python automation, and evidence-based frameworks for integrating macro data into your investment process — without pretending to time the market.

> **Important**: Macro analysis is useful for understanding risk context, not for market timing. The academic evidence strongly suggests that individual investors who attempt macro-driven market timing underperform passive strategies.

---

## Table of Contents

- [Indicator Reference Card](#indicator-reference-card)
- [FRED API: Getting Started](#fred-api-getting-started)
- [The Yield Curve](#the-yield-curve)
- [Inflation Indicators](#inflation-indicators)
- [Labor Market Indicators](#labor-market-indicators)
- [Leading Economic Indicators](#leading-economic-indicators)
- [Federal Reserve Policy Indicators](#federal-reserve-policy-indicators)
- [Market Stress & Sentiment Indicators](#market-stress--sentiment-indicators)
- [Python Dashboard: Macro Snapshot](#python-dashboard-macro-snapshot)
- [Historical Correlations: What Actually Predicts What](#historical-correlations-what-actually-predicts-what)
- [Data Sources Beyond FRED](#data-sources-beyond-fred)

---

## Indicator Reference Card

The 20 most-watched indicators with their FRED series IDs:

| Category | Indicator | FRED Series | Release Frequency | Lag |
|----------|-----------|-------------|------------------|-----|
| **Growth** | Real GDP Growth | `A191RL1Q225SBEA` | Quarterly | ~1 month |
| **Growth** | ISM Manufacturing PMI | `MANEMP` (proxy) | Monthly | ~1 week |
| **Inflation** | CPI All Items YoY | `CPIAUCSL` | Monthly | ~2 weeks |
| **Inflation** | Core CPI (ex Food/Energy) | `CPILFESL` | Monthly | ~2 weeks |
| **Inflation** | PCE Price Index | `PCEPI` | Monthly | ~4 weeks |
| **Inflation** | Core PCE (Fed's preferred) | `PCEPILFE` | Monthly | ~4 weeks |
| **Inflation** | 5Y5Y Break-even Inflation | `T5YIFR` | Daily | Real-time |
| **Labor** | Unemployment Rate | `UNRATE` | Monthly | ~1 week |
| **Labor** | Initial Jobless Claims | `ICSA` | Weekly | ~1 week |
| **Labor** | Nonfarm Payrolls | `PAYEMS` | Monthly | ~1 week |
| **Labor** | Wage Growth (AHE YoY) | `CES0500000003` | Monthly | ~1 week |
| **Rates** | Federal Funds Rate | `FEDFUNDS` | Monthly | ~1 week |
| **Rates** | 2-Year Treasury | `DGS2` | Daily | Next day |
| **Rates** | 10-Year Treasury | `DGS10` | Daily | Next day |
| **Rates** | 10Y–2Y Spread | `T10Y2Y` | Daily | Next day |
| **Credit** | Investment Grade Spread | `BAMLC0A0CM` | Daily | Next day |
| **Credit** | High Yield Spread | `BAMLH0A0HYM2` | Daily | Next day |
| **Housing** | Housing Starts | `HOUST` | Monthly | ~3 weeks |
| **Sentiment** | VIX | `VIXCLS` | Daily | Same day |
| **Money** | M2 Money Supply | `M2SL` | Weekly | ~1 week |

---

## FRED API: Getting Started

**Get your free API key**: [fred.stlouisfed.org/docs/api/api_key.html](https://fred.stlouisfed.org/docs/api/api_key.html)
- Free to register, 1,000 requests/day, no rate limiting per minute for most use cases.

```bash
pip install fredapi pandas matplotlib
```

### Base Usage

```python
from fredapi import Fred
import pandas as pd

fred = Fred(api_key='YOUR_FREE_API_KEY')

# Fetch a single series
cpi = fred.get_series('CPIAUCSL', observation_start='2020-01-01')
print(cpi.tail())

# Fetch with metadata
info = fred.get_series_info('CPIAUCSL')
print(info['title'])           # "Consumer Price Index for All Urban Consumers: All Items in U.S. City Average"
print(info['frequency_short']) # "M" (monthly)
print(info['units'])           # "Index 1982-1984=100"

# Search for series
results = fred.search('personal consumption expenditures')
print(results[['id', 'title', 'frequency_short']].head(10))
```

### Environment Variable Setup (Recommended)

```python
import os
from fredapi import Fred

# Set in your .env or shell: export FRED_API_KEY="your_key_here"
fred = Fred(api_key=os.environ.get('FRED_API_KEY'))
```

---

## The Yield Curve

The yield curve — specifically the 10-Year minus 2-Year Treasury spread — is one of the most-studied recession predictors in economics. An inverted yield curve (spread < 0) has preceded every U.S. recession since 1955.

**Important caveat**: The yield curve predicts recessions with a lag of 12–24 months on average, and multiple false signals have occurred. It is a risk signal, not a market timing tool.

```python
from fredapi import Fred
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.dates as mdates

fred = Fred(api_key='YOUR_KEY')

def plot_yield_curve_and_recessions(start: str = '2000-01-01') -> None:
    """
    Plot 10Y-2Y spread with NBER recession shading.
    """
    spread = fred.get_series('T10Y2Y', observation_start=start)
    recessions = fred.get_series('USREC', observation_start=start)  # 1=recession

    fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(12, 8), sharex=True)

    # Plot individual yields
    gs10 = fred.get_series('GS10', observation_start=start)
    gs2  = fred.get_series('DGS2', observation_start=start)
    ax1.plot(gs10.index, gs10.values, label='10-Year Treasury', color='#1f77b4')
    ax1.plot(gs2.index,  gs2.values,  label='2-Year Treasury',  color='#ff7f0e')
    ax1.set_ylabel('Yield (%)')
    ax1.set_title('U.S. Treasury Yields')
    ax1.legend()
    ax1.grid(True, alpha=0.3)

    # Plot spread
    ax2.plot(spread.index, spread.values, color='#2ca02c', linewidth=1.5)
    ax2.axhline(y=0, color='red', linestyle='--', alpha=0.7, label='Zero Line')
    ax2.fill_between(spread.index, spread.values, 0,
                     where=(spread.values < 0), alpha=0.3, color='red', label='Inversion')

    # Add recession shading
    in_recession = False
    start_date = None
    for date, val in recessions.items():
        if val == 1 and not in_recession:
            in_recession = True
            start_date = date
        elif val == 0 and in_recession:
            ax2.axvspan(start_date, date, alpha=0.15, color='gray', label='Recession' if start_date == recessions[recessions==1].index[0] else '')
            in_recession = False

    ax2.set_ylabel('Spread (pp)')
    ax2.set_title('10Y–2Y Treasury Spread (Inversion = Recession Warning)')
    ax2.legend()
    ax2.grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('yield_curve_spread.png', dpi=150, bbox_inches='tight')
    print("Chart saved: yield_curve_spread.png")
    plt.show()

plot_yield_curve_and_recessions('2000-01-01')
```

### Current Yield Curve Shape

```python
def get_current_yield_curve() -> pd.Series:
    """Fetch the current U.S. Treasury yield curve."""
    maturities = {
        '3M': 'DTB3', '6M': 'DTB6',
        '1Y': 'DGS1', '2Y': 'DGS2', '3Y': 'DGS3',
        '5Y': 'DGS5', '7Y': 'DGS7', '10Y': 'DGS10',
        '20Y': 'DGS20', '30Y': 'DGS30'
    }
    curve = {}
    for label, series_id in maturities.items():
        data = fred.get_series(series_id)
        curve[label] = data.dropna().iloc[-1]

    return pd.Series(curve, name=f"Yield Curve ({pd.Timestamp.now().date()})")

curve = get_current_yield_curve()
print(curve)
```

---

## Inflation Indicators

### CPI vs. PCE: What's the Difference?

| Metric | What It Measures | Fed Target | Updated | Key Difference |
|--------|-----------------|-----------|---------|----------------|
| CPI | Fixed basket of goods, urban consumers | Not official target | Monthly | Higher weight on shelter, OER |
| Core CPI | CPI ex food & energy | Not official target | Monthly | Used for wage negotiations |
| PCE | Personal consumption expenditures, chain-weighted | 2% (Fed's official) | Monthly | Adjusts for substitution behavior |
| Core PCE | PCE ex food & energy | 2% (Fed's target) | Monthly | Fed's preferred inflation gauge |

```python
def inflation_dashboard(start: str = '2015-01-01') -> pd.DataFrame:
    """Fetch key inflation series and compute YoY change."""
    series = {
        'CPI': 'CPIAUCSL',
        'Core CPI': 'CPILFESL',
        'PCE': 'PCEPI',
        'Core PCE': 'PCEPILFE',
        '5Y5Y Breakeven': 'T5YIFR',
    }

    data = {}
    for name, sid in series.items():
        raw = fred.get_series(sid, observation_start=start)
        if name == '5Y5Y Breakeven':
            data[name] = raw  # Already in % terms
        else:
            data[name] = raw.pct_change(12) * 100  # YoY %

    df = pd.DataFrame(data).dropna(how='all')
    df.index = pd.to_datetime(df.index)
    return df.round(2)

infl = inflation_dashboard()
print(f"\nLatest inflation readings ({infl.index[-1].date()}):")
print(infl.iloc[-1].to_string())
```

### Shelter Inflation (Why CPI Is Often Higher Than PCE)

CPI gives shelter (rent + owners' equivalent rent) approximately 34% weight — the highest single component. OER is measured with a significant lag (6–18 months). This causes CPI to lag actual housing market conditions. When analyzing CPI, always check "CPI ex-shelter" separately.

```python
# CPI ex-shelter (lagged signal stripped out)
cpi_ex_shelter = fred.get_series('CUUR0000SA0L2')
cpi_shelter_only = fred.get_series('CUSR0000SAH1')
```

---

## Labor Market Indicators

### The Jobs Report Anatomy

The BLS releases the Employment Situation Summary on the first Friday of each month. Key components:

```python
labor_series = {
    'Unemployment Rate':           'UNRATE',
    'Nonfarm Payrolls (000s)':     'PAYEMS',       # Level; compute MoM change
    'Labor Force Participation':   'CIVPART',
    'Prime-Age LFPR (25-54)':      'LNS11300060',  # Better signal than headline
    'Avg Hourly Earnings YoY':     'CES0500000003', # Need pct_change(12)
    'U-6 Underemployment Rate':    'U6RATE',        # Broader measure
    'Initial Jobless Claims':      'ICSA',          # Weekly leading indicator
    'Continued Claims':            'CCSA',
}

def jobs_dashboard(start='2020-01-01') -> pd.DataFrame:
    snapshots = {}
    for name, sid in labor_series.items():
        s = fred.get_series(sid, observation_start=start)
        if 'Payrolls' in name:
            s = s.diff()  # Convert level to monthly change
        if 'Earnings' in name:
            s = s.pct_change(12) * 100  # YoY %
        snapshots[name] = s.iloc[-1]

    return pd.Series(snapshots)

print(jobs_dashboard())
```

### Why Initial Jobless Claims Matter

Initial claims are released every Thursday and are the **most timely leading labor indicator** — data is only 5 days old. A sustained rise above 250,000–300,000 (in 2026 labor market context) historically signals labor market softening.

```python
claims = fred.get_series('ICSA', observation_start='2019-01-01')
# 4-week moving average (smooths seasonal noise)
claims_4wma = claims.rolling(4).mean()
```

---

## Leading Economic Indicators

### The Conference Board LEI

The LEI (Leading Economic Index) aggregates 10 leading indicators into one composite. A sustained decline (3+ months, especially by 3%+ cumulative) has historically preceded recessions.

*Note*: LEI is not on FRED; access via [Conference Board](https://www.conference-board.org/topics/us-leading-indicators) or paid providers. The FRED series for individual components can be assembled:

```python
lei_components = {
    'ISM New Orders':         'NAPMNOI',
    'Initial Claims (inv)':   'ICSA',
    'Housing Permits':        'PERMIT',
    'S&P 500':                'SP500',
    'Credit Spread (inv)':    'BAMLH0A0HYM2',
    'Consumer Expectations':  'UMCSENT',
    '10Y–Fed Funds Spread':   'T10YFF',
}
```

### PMI as a Leading Indicator

ISM Manufacturing PMI > 50 = expansion; < 50 = contraction. Below 45 historically correlated with recession.

```python
# ISM Manufacturing PMI — FRED doesn't have it directly; use proxy or manual update
# Alternative: Use the Chicago Fed National Activity Index (CFNAI)
cfnai = fred.get_series('CFNAI')
cfnai_3ma = cfnai.rolling(3).mean()
# CFNAI 3-month MA < -0.70 after a period of expansion → elevated recession probability
```

---

## Federal Reserve Policy Indicators

### Reading the Fed Funds Rate Path

```python
def fed_policy_context() -> dict:
    """Snapshot of current Fed policy environment."""
    fedfunds = fred.get_series('FEDFUNDS').iloc[-1]
    gs2 = fred.get_series('DGS2').dropna().iloc[-1]      # Market-implied near-term rate
    gs10 = fred.get_series('DGS10').dropna().iloc[-1]
    real_rate = gs10 - fred.get_series('T10YIE').dropna().iloc[-1]  # Real 10Y yield

    return {
        'Fed Funds Rate (current)': f"{fedfunds:.2f}%",
        '2Y Treasury (market implied)': f"{gs2:.2f}%",
        '10Y Treasury': f"{gs10:.2f}%",
        'Real 10Y Yield (10Y - Breakeven)': f"{real_rate:.2f}%",
        'Yield Curve (10Y-2Y)': f"{gs10 - gs2:.2f}pp",
    }

context = fed_policy_context()
for k, v in context.items():
    print(f"{k:<45} {v}")
```

### FOMC Meeting Calendar (2026)

The Federal Open Market Committee meets 8 times per year. Rate decisions are announced at 2:00 PM ET; minutes are released 3 weeks later. [Official schedule](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm).

---

## Market Stress & Sentiment Indicators

### VIX (CBOE Volatility Index)

```python
vix = fred.get_series('VIXCLS', observation_start='2020-01-01')

# VIX regime classification (approximate historical thresholds)
def classify_vix(level: float) -> str:
    if level < 15:   return "Low Fear (complacency risk)"
    if level < 20:   return "Normal"
    if level < 30:   return "Elevated Uncertainty"
    if level < 40:   return "High Fear"
    return "Extreme Fear (potential opportunity)"

current_vix = vix.iloc[-1]
print(f"VIX: {current_vix:.1f} — {classify_vix(current_vix)}")
```

### Credit Spreads

Credit spreads (difference between corporate bond yields and Treasuries) are excellent real-time stress indicators — they widen when credit risk rises, often before equity markets react.

```python
def credit_spread_alert(threshold_ig: float = 1.5, threshold_hy: float = 5.0) -> dict:
    """Alert when credit spreads exceed historical stress thresholds."""
    ig_spread = fred.get_series('BAMLC0A0CM').dropna().iloc[-1]
    hy_spread = fred.get_series('BAMLH0A0HYM2').dropna().iloc[-1]

    return {
        'IG Spread (OAS)': f"{ig_spread:.2f}%  {'⚠️ ELEVATED' if ig_spread > threshold_ig else '✅ Normal'}",
        'HY Spread (OAS)': f"{hy_spread:.2f}%  {'⚠️ ELEVATED' if hy_spread > threshold_hy else '✅ Normal'}",
        'Context — IG historical avg': "~1.2% (normal), >2% = stress, >3% = crisis",
        'Context — HY historical avg': "~4% (normal), >7% = stress, >10% = crisis",
    }

print(credit_spread_alert())
```

---

## Python Dashboard: Macro Snapshot

A single-script macro dashboard that generates a current snapshot of all key indicators:

```python
from fredapi import Fred
import pandas as pd
from datetime import datetime

fred = Fred(api_key='YOUR_KEY')

def macro_snapshot() -> pd.DataFrame:
    """Generate a current macro environment snapshot."""
    today = datetime.now().strftime('%Y-%m-%d')

    indicators = [
        # (name, series_id, transform, format_str)
        ('Fed Funds Rate',         'FEDFUNDS',     'last',     '{:.2f}%'),
        ('10Y Treasury',           'DGS10',        'last',     '{:.2f}%'),
        ('2Y Treasury',            'DGS2',         'last',     '{:.2f}%'),
        ('10Y-2Y Spread',          'T10Y2Y',       'last',     '{:.2f}pp'),
        ('Core PCE YoY',           'PCEPILFE',     'yoy',      '{:.2f}%'),
        ('Unemployment Rate',      'UNRATE',       'last',     '{:.1f}%'),
        ('Initial Claims (000s)',  'ICSA',         'last_k',   '{:.0f}k'),
        ('VIX',                    'VIXCLS',       'last',     '{:.1f}'),
        ('HY Credit Spread',       'BAMLH0A0HYM2', 'last',    '{:.2f}%'),
        ('IG Credit Spread',       'BAMLC0A0CM',   'last',     '{:.2f}%'),
        ('5Y5Y Breakeven',         'T5YIFR',       'last',     '{:.2f}%'),
    ]

    rows = []
    for name, sid, transform, fmt in indicators:
        try:
            s = fred.get_series(sid)
            s = s.dropna()
            if transform == 'last':
                val = s.iloc[-1]
            elif transform == 'yoy':
                val = s.pct_change(12).iloc[-1] * 100
            elif transform == 'last_k':
                val = s.iloc[-1] / 1000
            date = s.index[-1].date()
            rows.append({'Indicator': name, 'Value': fmt.format(val), 'As Of': str(date)})
        except Exception as e:
            rows.append({'Indicator': name, 'Value': f'Error: {e}', 'As Of': 'N/A'})

    return pd.DataFrame(rows).set_index('Indicator')

snapshot = macro_snapshot()
print(f"\n=== Macro Snapshot ({datetime.now().strftime('%Y-%m-%d')}) ===\n")
print(snapshot.to_string())
```

---

## Historical Correlations: What Actually Predicts What

Based on academic literature and empirical evidence. These are correlations, not causal trading signals.

| Indicator | Lead Time | Correlation with | Evidence Strength |
|-----------|-----------|-----------------|------------------|
| 10Y-2Y Inversion | 12–24 months | Recession onset | Strong (every recession since 1955) |
| ISM Manufacturing < 45 | 1–6 months | S&P 500 earnings decline | Moderate |
| Initial Claims rising trend | 3–6 months | Unemployment rise | Strong |
| HY Spread > 7% | Concurrent | Equity stress | Strong |
| VIX > 40 | Concurrent | Near-term market bottom | Moderate (contrarian) |
| M2 Money Supply growth | 12–18 months | CPI inflation | Historically strong; post-2020 relationship is debated |
| Core PCE | Concurrent | Fed rate decisions | Strong |
| Housing Starts | 6–12 months | GDP growth | Moderate |

**Key caveat**: These historical correlations come from a specific monetary regime (1980–2020). Post-2020 structural changes (higher neutral rate, supply-chain dynamics, fiscal dominance) may alter some relationships.

---

## Data Sources Beyond FRED

| Source | What's Unique | Access |
|--------|-------------|--------|
| **BLS.gov** | CPI microdata, occupational employment | Free API |
| **Census Bureau API** | Retail sales, housing, trade balance | Free API |
| **CME FedWatch** | Market-implied Fed rate probabilities | Web (no official API) |
| **World Bank** | International macro comparison | `pip install wbgapi` |
| **OECD Data** | Cross-country leading indicators | Free API |
| **Conference Board LEI** | Official composite leading index | Free monthly release |
| **ISM Reports** | PMI manufacturing and services | Monthly press release (free); historical via paid providers |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Particularly welcome:
- Updated historical threshold context (e.g., as post-2022 data changes historical averages)
- Non-US macro indicator equivalents (ECB, BOJ, PBOC)
- Scripts for parsing BLS CPI press release PDFs

---

## License

[CC0 1.0 Universal](LICENSE) — Public domain.
