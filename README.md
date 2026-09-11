# Institutional Multi-Asset Portfolio Strategy & Performance Analysis

## Overview

This project develops and evaluates an institutional multi-asset investment strategy for the **Aurora Foundation for Global Development**, managed under the simulated mandate of **Black Alpha Capital Mutual Fund**.

The project covers the complete institutional portfolio management process, from defining the Investment Policy Statement (IPS) and Strategic Asset Allocation (SAA) to portfolio optimization, ETF selection, currency risk management, performance attribution, rebalancing, and investment-policy compliance.

The portfolio is designed to balance long-term capital growth, liquidity requirements, ESG considerations, spending needs, and risk constraints while maintaining sufficient diversification across global asset classes.

---

## Investment Mandate

The portfolio begins with approximately **USD 120 million in assets under management (AUM)**, including a **USD 5 million donor-directed allocation to Sub-Saharan Africa**.

The investment mandate targets:

- **4% annual spending rate**
- **~7.2% minimum gross annual return**
- **10–12% target annualized volatility**
- **Maximum 20% 12-month peak-to-trough drawdown**
- At least **20% of assets available within three months**
- Maximum **30% non-USD currency exposure**
- Maximum **50% total equity exposure**
- ESG exclusions covering fossil fuels, tobacco, weapons, conflict minerals, and issuers with significant ESG violations
- No leverage, short selling, or speculative use of derivatives
- Derivatives permitted only for risk-management purposes

---

## Portfolio Construction Framework

### 1. Investment Policy Statement

An institutional Investment Policy Statement was developed to define:

- Investment and spending objectives
- Risk tolerance
- Liquidity requirements
- Strategic and tactical allocation limits
- ESG restrictions
- Currency exposure limits
- Governance responsibilities
- Rebalancing rules
- Performance benchmarks

The IPS provides the constraints used throughout the portfolio construction and monitoring process.

### 2. Capital Market Expectations

Long-term Capital Market Expectations (CME) were constructed using institutional forecasts for:

- Expected returns
- Volatility
- Cross-asset correlations
- Economic growth
- Inflation
- Interest rates
- Risk premia

The assumptions incorporate long-term forecasts from institutional asset managers including **J.P. Morgan** and **BNY Mellon**.

Scenario analysis was also performed using:

- **Optimistic scenario:** +20% adjustment to expected returns
- **Stress scenario:** +5% adjustment to expected volatility

These assumptions were used to determine long-term Strategic Asset Allocation.

### 3. Strategic Asset Allocation

The portfolio is diversified across seven major sub-asset classes:

| Asset Class | Strategic Role |
|---|---|
| U.S. Equity | Long-term capital growth |
| Developed ex-U.S. Equity | Geographic diversification |
| Emerging & Frontier Equity | Higher-growth market exposure |
| Global Investment-Grade Bonds | Income, liquidity, and risk stabilization |
| Emerging-Market Sovereign Bonds | Yield enhancement and diversification |
| Real Assets | Inflation protection and diversification |
| Alternatives / Commodities | Low-correlation exposure and portfolio resilience |

The strategic allocation is subject to allocation ranges established in the IPS.

---

## Black–Litterman Portfolio Optimization

The project applies the **Black–Litterman Absolute Views Model** to construct the ETF portfolio.

Unlike traditional mean-variance optimization, which can produce unstable allocations because of sensitivity to expected-return assumptions, the Black–Litterman framework combines:

1. Market-implied equilibrium returns
2. Capital market expectations
3. Investment views
4. Portfolio constraints

The resulting expected returns were used in a constrained optimization process designed to **maximize the portfolio Sharpe ratio**.

Key optimization constraints include:

- Portfolio weights must sum to 100%
- No short selling
- Asset-class weights must remain within IPS allocation limits
- Equity concentration limits
- ESG requirements
- Liquidity requirements

The optimized portfolio produced an estimated:

**Expected Return:** 20.54%  
**Expected Volatility:** 9.49%  
**Expected Sharpe Ratio:** 1.63

---

## ETF Implementation

The strategy is implemented primarily through liquid exchange-traded funds (ETFs).

Representative instruments include:

| Exposure | ETF |
|---|---|
| U.S. Growth Equity | QQQ |
| U.S. Growth Equity | SPYG |
| U.S. Growth Equity | VUG |
| ESG-Screened U.S. Equity | DSI |
| U.S. Momentum Equity | MTUM |
| Developed ex-U.S. Equity | VEU |
| Emerging Markets | VWO / EEM |
| Investment-Grade Bonds | VCSH |
| Emerging-Market Sovereign Bonds | VWOB |
| Real Assets / Nuclear Energy | NLR |
| Global Thematic Exposure | XT |
| Gold | GLD |

ETF selection considers liquidity, assets under management, expense ratios, historical performance, diversification characteristics, and suitability for the IPS mandate.

---

## Sub-Saharan Africa Carve-Out

A dedicated **USD 5 million allocation** was established to satisfy donor-directed investment requirements for Sub-Saharan Africa.

The allocation is implemented through:

- VanEck Africa ETF (**AFK**)
- iShares MSCI South Africa ETF (**EZA**)
- Africa-focused UCITS ETF exposure

The carve-out is separately monitored to maintain transparency and compliance with the donor mandate.

---

## Currency Risk Management

Because a significant portion of the African allocation is exposed to the **South African rand (ZAR)**, the project evaluates the impact of foreign-exchange movements on USD-denominated portfolio returns.

A **50% rolling currency hedge** was selected, covering approximately **USD 2.5 million** of the African allocation.

The hedge uses short-dated currency derivatives with approximately **1–3 month maturities**.

The partial hedge aims to:

- Reduce downside exposure during ZAR depreciation
- Retain some upside participation if ZAR appreciates
- Limit currency-driven portfolio volatility
- Maintain liquidity and flexibility

Unhedged, partially hedged, and fully hedged strategies are compared as part of the currency-risk analysis.

---

## Performance Evaluation

Portfolio performance is evaluated against a **Composite Market Index (CMI)** representing the portfolio's strategic asset classes.

The benchmark incorporates indices representing:

- U.S. equities
- Developed international equities
- Emerging-market equities
- U.S. investment-grade bonds
- Emerging-market sovereign bonds
- Real assets
- Gold / commodities

Performance evaluation includes:

- Absolute return
- Volatility
- Sharpe ratio
- Treynor ratio
- Jensen's Alpha
- M² measure
- T² measure
- Tracking error
- Allocation effect
- Security-selection effect
- Asset-class performance attribution

---

## Key Results

During the evaluation period, the portfolio reported:

| Metric | Portfolio | Composite Benchmark |
|---|---:|---:|
| Annual Return | **27.68%** | **14.02%** |
| Annualized Volatility | **11.98%** | **12.40%** |
| Sharpe Ratio | **1.89** | **0.72** |
| Treynor Ratio | **0.22** | **0.09** |

The portfolio therefore generated approximately **13.66 percentage points of annual outperformance** relative to the benchmark while maintaining slightly lower realized volatility.

Additional results include:

- **Jensen's Alpha:** 13.36%
- **Tracking Error:** approximately 1.12%
- Strongest attribution contribution from U.S. equities
- Positive diversification contribution from real assets
- Portfolio NAV reaching approximately **USD 153.35 million**
- Approximately **27.8% increase in total portfolio value** from the initial AUM

The Sub-Saharan Africa allocation also generated positive performance, although USD-denominated returns experienced greater short-term volatility because of exchange-rate movements.

---

## Performance Attribution

Performance attribution separates excess return into:

**Allocation Effect**  
Measures the impact of overweighting or underweighting specific asset classes relative to the benchmark.

**Selection Effect**  
Measures the contribution from selecting ETFs that outperform or underperform their respective benchmark exposures.

U.S. equities represented the largest positive contributor to portfolio performance, while real assets also provided meaningful diversification and excess return.

The analysis indicates that portfolio outperformance was driven primarily by asset selection and strategic exposure rather than aggressive tactical allocation.

---

## Portfolio Monitoring & Rebalancing

Portfolio weights and monthly returns were monitored throughout the investment period.

The strategy remained largely aligned with the Strategic Asset Allocation, with tactical deviations limited by the IPS.

Rebalancing is triggered when portfolio weights move outside approved allocation ranges or when portfolio risk characteristics materially deviate from policy objectives.

The portfolio is also monitored for:

- Volatility
- Drawdown
- Currency exposure
- Liquidity
- ESG compliance
- Asset concentration
- Benchmark deviation

---

## IPS Compliance

The portfolio was evaluated against the Investment Policy Statement throughout the reporting period.

The compliance review covered:

- 10–12% volatility target
- Maximum 20% drawdown
- Liquidity requirements
- ESG exclusions
- Investment-grade fixed income requirement
- Equity concentration limits
- ±5% tactical allocation bands
- Currency exposure limits
- Derivatives used only for hedging
- USD 5 million Sub-Saharan Africa mandate
- Use of liquid ETF instruments

The portfolio was reported as **compliant with all major IPS requirements during the evaluation period**.

---

## Limitations

Several limitations should be considered when interpreting the results.

The Black–Litterman model remains dependent on assumptions regarding expected returns, correlations, and investor views. ETF selection also contains an element of judgment because ESG characteristics, thematic exposure, and institutional forecasts influence security selection.

The model may underestimate extreme market risks when return distributions exhibit skewness, kurtosis, or fat tails.

The portfolio could also benefit from a larger explicit cash or short-term liquidity allocation to strengthen its ability to meet liquidity requirements during stressed market conditions.

Potential extensions include:

- Student-t return distributions
- Extreme Value Theory
- Monte Carlo stress testing
- Alternative risk models
- Machine-learning-assisted asset selection
- Dynamic tactical asset allocation
- Transaction-cost-aware optimization

---

## Repository Contents

```text
├── BlackAlpha-Capital-IPS-Submission.pdf
│   └── Investment Policy Statement and strategic allocation framework
│
├── Institutional-Multi-Asset-Portfolio-Strategy-Performance-Report.pdf
│   └── Portfolio construction, Black–Litterman optimization,
│       hedging analysis, performance evaluation and compliance
│
└── README.md
    └── Project documentation
