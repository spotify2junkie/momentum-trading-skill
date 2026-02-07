# Momentum Trading Strategy

A comprehensive momentum trading skill based on academic research (Jegadeesh & Titman, 1993) and modern backtesting results. **"The trend is your friend until it ends."**

## Core Principle

**Momentum = Persistency** - Assets that have performed well (poorly) over the past 3-12 months tend to continue performing well (poorly) in the near future.

**Academic Foundation:** [Jegadeesh & Titman (1993)](https://www.bauer.uh.edu/rsusmel/phd/jegadeesh-titman93.pdf) - Returns to Buying Winners and Selling Losers, with 17,770+ citations confirming the momentum effect persists across 30+ years.

---

## When to Use This Skill

- **Trending Markets:** When clear directional movement exists
- **High Volatility:** Momentum strategies thrive in volatile conditions
- **Cross-Asset Selection:** Choosing which stocks/ETFs to buy or short
- **Position Management:** When to add to winners, cut losers
- **Market Timing:** Entering after confirmed momentum, exiting when it fades

---

## Strategy Types

### 1. 52-Week High Strategy (Cross-Sectional)

**Research Backing:** [QuantifiedStrategies 52-Week High](https://www.quantifiedstrategies.com/52-week-high-strategy/) | [Academic Study: 2.14% Abnormal Returns](https://www.atlantis-press.com/article/55914322.pdf)

**The Setup:**
- Buy stocks trading within 5-10% of their 52-week high
- Sell/avoid stocks trading near 52-week lows
- Rebalance monthly

**Why It Works:**
- Near-52-week-high stocks show positive momentum
- Institutional money flows into winners
- Breakout psychology attracts more buyers

**Entry Rules:**
```
1. Price >= 90% of 52-week high
2. 50-day SMA > 200-day SMA (trend filter)
3. Volume > 20-day average (confirmation)
4. Enter on next day open
```

**Exit Rules:**
```
1. Price drops 15% from entry (stop-loss)
2. Or hold for 1-6 months (depending on strategy variant)
3. Rebalance monthly (rotate into new 52-week high stocks)
```

**Backtest Results:**
- Abnormal returns: +2.14% (academic study)
- Outperforms over 6-12 month horizons
- Works across multiple markets

---

### 2. Moving Average Crossover (Trend Following)

**Research Backing:** [Golden Cross Strategies](https://www.osl.com/hk-en/academy/article/the-5-most-powerful-golden-cross-trading-strategies) | [MA Crossover Guide](https://trendspider.com/learning-center/moving-average-crossover-strategies/)

**The Setup:**
- **Golden Cross:** 50 SMA crosses above 200 SMA = BULLISH
- **Death Cross:** 50 SMA crosses below 200 SMA = BEARISH

**Entry Rules:**
```
Long Entry:
1. 50 SMA crosses ABOVE 200 SMA
2. Price above both MAs
3. Wait for crossover confirmation (2-3 days)
4. Enter on pullback to MAs

Short Entry:
1. 50 SMA crosses BELOW 200 SMA
2. Price below both MAs
3. Wait for confirmation
4. Enter on rally to MAs
```

**Exit Rules:**
```
1. Opposite crossover signal
2. Or trailing stop: 2 x ATR below price (for longs)
3. Or take profit at 1:3 risk-reward ratio
```

**Variations:**
- **9/21 EMA:** Short-term swing trading
- **20/50 EMA:** Medium-term trends
- **50/200 SMA:** Long-term trend following

---

### 3. RSI Momentum Strategy

**Research Backing:** [Best RSI Settings 2025](https://eplanetbrokers.com/en-US/training/best-rsi-settings-for-5-minute-charts) | [RSI Strategy 91% Win Rate](https://www.quantifiedstrategies.com/rsi-trading-strategy/)

**The Setup:**
- Use RSI to identify momentum extremes AND continuation
- **Trend-following RSI:** Buy when RSI breaks above 50 in uptrend

**Entry Rules (Trend Following):**
```
1. Price above 200 SMA (uptrend)
2. RSI pulls back to 40-50 zone
3. RSI breaks back above 50
4. Enter on next candle open
```

**Entry Rules (Divergence):**
```
1. Price makes lower low, RSI makes higher low
2. Wait for RSI break above 50
3. Enter with stop below recent low
```

**RSI Settings by Timeframe:**
- **Scalping (5-min):** RSI 5-7, levels 80/20
- **Day Trading (15-60 min):** RSI 9-12, levels 70/30
- **Swing Trading (Daily):** RSI 14, levels 70/30

**Exit Rules:**
```
1. RSI reaches 70+ (take partial profit)
2. RSI breaks below 50 (exit remaining)
3. Or trailing stop at 2-ATR
```

---

### 4. Sector Rotation Strategy (ETF Momentum)

**Research Backing:** [Sector ETF Momentum Map](https://www.ssga.com/de/en_gb/intermediary/insights/sector-etf-momentum-map) | [RRG Visualization](https://articles.stockcharts.com/article/articles-rrg-2025-07-using-relative-rotation-graphs-to-visualize-sector-rotation/)

**The Setup:**
- Rotate capital into strongest sectors each month
- Use relative strength vs. S&P 500

**Entry Rules:**
```
1. Calculate 3-month return for each sector ETF
2. Calculate 6-month return for each sector ETF
3. Rank sectors by combined score
4. Buy top 2-3 sectors
5. Equal weight positions
```

**Major Sector ETFs:**
- XLK (Technology)
- XLF (Financials)
- XLV (Healthcare)
- XLE (Energy)
- XLI (Industrials)
- XLY (Consumer Discretionary)
- XLP (Consumer Staples)
- XLB (Materials)
- XLU (Utilities)
- XLRE (Real Estate)

**Rebalancing:**
- Monthly rotation
- Sell sectors that fall out of top 3
- Buy new top sectors

---

### 5. MACD Momentum Strategy

**Research Backing:** [MACD Golden Cross Strategy](https://github.com/fmzquant/strategies/blob/master/MACD%E9%87%91%E5%8F%89%E6%AD%BB%E5%8F%89%E8%B6%8B%E5%8A%BF%E8%B7%9F%E8%B8%AA%E7%AD%96%E7%95%A5MACD-Golden-Cross-Death-Cross-Trend-Following-Strategy.md)

**The Setup:**
- MACD Line (12 EMA - 26 EMA) crosses Signal Line (9 EMA)
- Confirm with histogram

**Entry Rules:**
```
Long Entry:
1. MACD line crosses ABOVE signal line (bullish crossover)
2. Histogram turns positive
3. Price above 200 SMA (trend filter)
4. Enter on next candle open

Short Entry:
1. MACD line crosses BELOW signal line
2. Histogram turns negative
3. Price below 200 SMA
4. Enter on next candle open
```

**Exit Rules:**
```
1. Opposite MACD crossover
2. Or take profit at 1:2 risk-reward
3. Or trailing stop at 2-ATR
```

---

## Risk Management (Critical!)

### ATR-Based Position Sizing

**Research Backing:** [Position Sizing in Momentum](https://www.quantifiedstrategies.com/position-sizing-in-momentum-trading-strategies/) | [ATR Trading Guide](https://blog.traderspost.io/article/atr-trading-strategies-guide)

**The Formula:**
```
Position Size = (Account Risk%) / (ATR × 2)

Example:
- Account: $10,000
- Risk per trade: 2% ($200)
- ATR: $2
- Stop distance: 2 × ATR = $4
- Position size: $200 / $4 = 50 shares
```

**Key Principle:**
- Higher volatility → Smaller position size
- Lower volatility → Larger position size
- **Inverse relationship: As ATR increases, position size decreases exponentially**

### Stop-Loss Placement

**Based on ATR:**
- Conservative: 1 × ATR
- Standard: 2 × ATR
- Aggressive: 3 × ATR

**Example:**
- Stock price: $100
- 14-day ATR: $3
- Standard stop-loss: $100 - ($3 × 2) = $94

### Drawdown Management

**Research Backing:** [Reducing Drawdowns 2025](https://www.robeco.com/en-int/insights/2025/05/quant-chart-successfully-reducing-drawdowns) | [Momentum Crash Risks](https://www.franklintempleton.com.hk/en-hk/articles/2025/alternatives/hedge-fund-strategy-outlook-fourth-quarter-2025)

**Momentum Crash Warning Signs:**
1. Sudden spike in volatility (VIX > 30)
2. Market regime change (trend to range)
3. Correlation breakdown (winners stop moving together)
4. Negative momentum reversals sharply

**Protective Actions:**
- Reduce position sizes by 50%
- Tighten stops to 1 × ATR
- Take profits earlier
- Move to cash during uncertainty

---

## The Impossible Triangle (Reality Check)

You can only have TWO of these:
1. **High Win Rate**
2. **High Risk-Reward**
3. **High Trading Frequency**

**Momentum Trading Choice:**
- ✅ High Risk-Reward (1:3 or better)
- ✅ High Frequency (many opportunities)
- ❌ Lower Win Rate (40-50%)

**Accept This Reality:**
- You will lose ~50% of trades
- But winners will be 2-3x larger than losers
- Patience with winners is critical
- Quick cuts on losers is mandatory

---

## Decision Checklist

Before ANY momentum trade, ask:

### Entry Questions
- [ ] Is there clear directional momentum?
- [ ] Is price above/below key MAs (trend confirmation)?
- [ ] Is volume above average (participation)?
- [ ] What is my stop-loss price (ATR-based)?
- [ ] What is my target (1:2 or 1:3 risk-reward minimum)?
- [ ] Is position size correct for volatility?

### During Trade Questions
- [ ] Is momentum still intact (MA alignment)?
- [ ] Has volume dried up (exhaustion signal)?
- [ ] Are we at key resistance/support (take profit zone)?
- [ ] Am I emotional (fear/greedy)?

### Exit Questions
- [ ] Has the original thesis changed?
- [ ] Has momentum reversed (MA crossover)?
- [ ] Is it time to take partial profits?
- [ ] Should I trail my stop?

---

## Quick Reference: Buy/Sell Signals

### Strong Buy Signals (Momentum Long)
- ✅ Price breaks above 52-week high with volume
- ✅ Golden Cross (50 SMA > 200 SMA)
- ✅ RSI breaks above 50 after pullback (in uptrend)
- ✅ MACD bullish crossover with positive histogram
- ✅ Price breaks above resistance with expansion

### Strong Sell Signals (Momentum Short)
- ✅ Price breaks below 52-week low with volume
- ✅ Death Cross (50 SMA < 200 SMA)
- ✅ RSI breaks below 50 after rally (in downtrend)
- ✅ MACD bearish crossover with negative histogram
- ✅ Price breaks below support with expansion

### Avoid Trading When
- ❌ No clear trend (sideways chop)
- ❌ Volume is declining (no participation)
- ❌ VIX > 35 (extreme volatility)
- ❌ Major news events pending (earnings, Fed)
- ❌ Correlation breakdown (winners diverging)

---

## Analysis Template

When asked to analyze a momentum opportunity:

```
1. TIMEFRAME: [Swing/Day Trading/Position]
2. TREND STATUS: [Uptrend/Downtrend/Range] - [MA alignment]
3. MOMENTUM STRENGTH: [Strong/Moderate/Weak] - [RSI/MACD reading]
4. PATTERN: [52-week high/MA crossover/RSI setup/etc.]
5. ENTRY SIGNAL: [Buy/Sell/Wait] - [Specific trigger]
6. ENTRY PRICE: [Level]
7. STOP-LOSS: [Level] - [ATR multiple used]
8. TARGET(S): [Level] - [Risk-reward ratio]
9. POSITION SIZE: [Shares/Contracts] - [Based on ATR]
10. CONFIDENCE: [High/Medium/Low]
11. REASONING: [Brief explanation with references]
```

---

## Sources & Further Reading

**Academic Research:**
- [Jegadeesh & Titman (1993) - Original Momentum Paper](https://www.bauer.uh.edu/rsusmel/phd/jegadeesh-titman93.pdf)
- [30-Year Momentum Review (2023)](https://www.sciencedirect.com/science/article/abs/pii/S0927538X23002731)

**Strategy Resources:**
- [Top Momentum Strategies 2025](https://chartswatcher.com/pages/blog/top-momentum-trading-strategies-for-profitable-trading-in-2025)
- [Best Indicator Combinations 2025](https://prorsi.com/blog/best-combination-of-indicators-in-2025-master-trend,-momentum---trade-management)
- [TradingView Indicator Backtests](https://www.reddit.com/r/options/comments/1ilz2y0/i_backtested_tradingviews_top_indicators_here_are/)

**Risk Management:**
- [ATR Position Sizing Guide](https://blog.traderspost.io/article/atr-trading-strategies-guide)
- [Dynamic Position Sizing 2025](https://internationaltradinginstitute.com/blog/dynamic-position-sizing-and-risk-management-in-volatile-markets/)

**Sector Rotation:**
- [SSGA Sector Momentum Map](https://www.ssga.com/de/en_gb/intermediary/insights/sector-etf-momentum-map)
- [Relative Rotation Graphs](https://articles.stockcharts.com/article/articles-rrg-2025-07-using-relative-rotation-graphs-to-visualize-sector-rotation/)

---

*Disclaimer: Momentum trading involves substantial risk. Past performance does not guarantee future results. Always use proper risk management and never risk more than you can afford to lose. The momentum effect has been documented academically but can experience extended drawdowns.*
