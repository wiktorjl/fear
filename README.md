# Market Fear Gauge

A comprehensive market sentiment indicator for TradingView built in Pine Script v5. It combines multiple fear/greed components to analyze market conditions and generate trading signals.

<img width="1583" height="514" alt="image" src="https://github.com/user-attachments/assets/08226f5f-e9f2-434e-b212-da5120254ab0" />

## Features

- **VIX Component** - Volatility index analysis with Williams VIX Fix fallback
- **Market Breadth** - McClellan Oscillator, volume breadth, high-low index
- **Put/Call Ratio** - Multiple P/C ratios with smart money indicators
- **Safe Haven Flow** - Gold, bonds, dollar, yen strength analysis
- **Crypto Fear** - Bitcoin volatility, dominance, correlation metrics

## Signal Types

- Multi-level threshold signals (extreme/moderate fear/greed)
- Momentum-based early warning signals
- Divergence detection between price and sentiment

## Technical Details

- Adaptive z-score normalization for component comparison
- Adaptive smoothing based on volatility regimes
- Multi-timeframe analysis for enhanced sensitivity
- Fallback calculations when external data is unavailable
- Real-time information table with current metrics

## Usage

1. Open TradingView
2. Add a new indicator
3. Paste the contents of `fear.pine` into the Pine Script editor
4. Configure component weights and sensitivity to your preference

## How to Read the Market Fear Gauge Pro

### The Main Line

The thick colored line is the composite fear/greed score. It synthesizes eight independent market signals into a single reading.

**In Z-Score mode (default):**

- **Above +1.0** — Extreme Fear. Markets are pricing in significant risk. Historically a contrarian buy zone.
- **+0.5 to +1.0** — Moderate Fear. Caution is elevated but not at extremes. Watch for acceleration.
- **-0.5 to +0.5** — Neutral. No strong sentiment bias. Trade your levels, not the gauge.
- **-1.0 to -0.5** — Moderate Greed. Complacency is building. Tighten stops, reduce risk.
- **Below -1.0** — Extreme Greed. Markets are stretched. Contrarian sell zone.

**In CNN-Style 0-100 mode:**

- **0-25** — Extreme Fear (buy zone)
- **25-45** — Moderate Fear
- **45-55** — Neutral
- **55-75** — Moderate Greed
- **75-100** — Extreme Greed (sell zone)

The line changes color to match the current zone: green in fear territory, red in greed territory, gray in neutral.

### Color Zones (Background Fills)

The shaded bands between the horizontal threshold lines give you an at-a-glance read of which regime the gauge is in. Deeper green = deeper fear. Deeper red = deeper greed. You want to be buying when the line is sitting in green and selling when it's sitting in red.

### The Momentum Histogram

The cyan histogram at the baseline shows the *rate of change* of the fear gauge over the last 10 bars, scaled by 5x for visibility.

- **Rising cyan bars** — Fear is increasing (sentiment deteriorating). If you're looking for longs, momentum is moving in your favor.
- **Falling cyan bars** — Fear is decreasing / greed is building. Bullish momentum is fading or bearish sentiment is taking hold.

The histogram is most useful for timing entries within a zone. The gauge might be in "moderate fear" for weeks — the histogram tells you whether it's getting worse (keep waiting) or improving (opportunity may be passing).

### Triangle Signals

**Large triangles** — Extreme threshold crossovers. These are your highest-conviction signals.
- **Green triangle (bottom):** Gauge crossed into extreme fear. Strong contrarian buy signal.
- **Red triangle (top):** Gauge crossed into extreme greed. Strong contrarian sell signal.

**Small triangles** — Moderate threshold crossovers. Early warnings.
- **Small green triangle (bottom):** Crossed into moderate fear. Get watchlists ready.
- **Small red triangle (top):** Crossed into moderate greed. Start thinking about hedges.

**Tiny circles** — Momentum-based early signals (require both momentum direction and acceleration to align).
- **Lime circle (bottom):** Fear momentum building with positive acceleration while gauge is in the fear half. Earliest buy signal — lower conviction but better price.
- **Orange circle (top):** Greed momentum building with negative acceleration while gauge is in the greed half. Earliest sell signal.

### The Info Table (Top Right)

The table gives you the real-time decomposition:

| Row | What It Tells You |
|---|---|
| **FEAR GAUGE** | Current composite reading and actionable signal (BUY / SELL / WAIT) |
| **Momentum** | 10-bar rate of change with acceleration arrow (↑ accelerating, ↓ decelerating) |
| **VIX/Vol** | Implied volatility z-score. Green = elevated fear, Red = suppressed/complacent |
| **Breadth** | Market internals z-score. Green = washed out breadth (contrarian bullish), Red = overextended |
| **Put/Call** | Options sentiment z-score. Green = heavy put buying (fear), Red = call-heavy (greed) |
| **Safe Haven** | Gold/silver ratio, dollar, bonds, yen z-score. Green = flight to safety, Red = risk-on |
| **Crypto** | BTC volatility, dominance shifts, correlation z-score. Green = crypto stress, Red = risk appetite |
| **Vol Regime** | Current volatility percentile rank (0-100%). Above 70% = high vol regime, below 30% = low vol |

Use the component breakdown to identify *what is driving* the composite reading. A fear gauge spike driven purely by VIX tells a different story than one driven by breadth collapse + safe haven flows + junk bond stress. The more components aligned, the higher your conviction.

### How to Use It in Practice

**The gauge is a filter, not a signal generator.** It tells you *when* conditions favor a particular direction — not *where* to enter. Combine it with your price levels, volume profile, and order flow.

**Best use cases:**

- Gauge in extreme fear + price at a key support level = high-conviction long
- Gauge in extreme greed + price at resistance + momentum divergence = high-conviction short
- Gauge neutral = trade your plan, the gauge has nothing to add
- Component divergence (e.g., VIX elevated but breadth healthy) = mixed regime, reduce size

**What to watch for:**

- **Momentum acceleration shifts** are the earliest warnings. The histogram turning before the main line crosses a threshold is your heads-up.
- **Component divergences** within the table. If most components are green but one is deep red, investigate why — that outlier might be leading or it might be noise.
- **Vol regime** above 70% amplifies the VIX component weight automatically. In high-vol regimes, the gauge becomes more VIX-sensitive by design — be aware of this when interpreting readings.
