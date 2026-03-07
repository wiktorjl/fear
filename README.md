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

