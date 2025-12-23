# Mark Price

The mark price represents the fair value of a perpetual contract on AZX. It is designed to track the underlying spot market while remaining resistant to short-term volatility, low-liquidity trades, and price manipulation.

All critical risk-related calculations on AZX—including unrealized profit and loss (PnL), margin sufficiency checks, forced liquidation, and auto-deleveraging—use the mark price rather than the last traded price.

---

## Purpose of the Mark Price

Perpetual contracts can temporarily trade at a premium or discount relative to the spot market. If liquidation and margin calculations relied solely on the last traded price, traders could be unfairly liquidated due to transient price spikes or thin liquidity.

The mark price mitigates this risk by providing a stable, manipulation-resistant reference price.

---

## Mark Price Calculation Overview

For perpetual contracts, the mark price is calculated based on the underlying index price and a decaying funding basis component.

The final mark price is selected using a median-based mechanism that incorporates multiple reference values.

---

## Core Formula

**Mark Price = Median (Price 1, Price 2, Contract Price)**

Where:

---

### Price 1

Price 1 represents an index-based projection that accounts for time remaining until the next funding event.

**Price 1 = Index Price × (1 + Margin Rate × (Time to Next Funding ÷ Funding Interval))**

This component reflects the expected convergence of the perpetual contract price toward the spot price over the funding period.

---

### Price 2

Price 2 incorporates the recent basis between the perpetual contract and the index price.

**Price 2 = Index Price + Moving Average Basis × (1 + Margin Rate)**

---

### Contract Price

The contract price refers to the most recent traded price of the perpetual contract in the order book.

---

## Moving Average Basis

The moving average basis measures the average deviation between the perpetual market and the underlying index.

It is calculated as:

**Moving Average Basis = Moving Average of ((Best Bid + Best Ask) ÷ 2 − Index Price)**

The basis is sampled over a rolling 30-minute window to smooth short-term fluctuations.

---

## Median Selection Mechanism

Once Price 1, Price 2, and the Contract Price are calculated, the system selects the median value as the final mark price.

This median-based approach ensures that extreme outliers—whether from sudden trades or reference price anomalies—do not disproportionately affect liquidation or margin outcomes.

---

## Deviation Protection

If the deviation between the index price and the calculated mark price exceeds a predefined threshold (for example, greater than 1%), additional safeguards are applied.

In such cases:
- The mark price may be anchored directly to Price 2
- This prevents excessive divergence during abnormal market conditions

---

## Fallback Protection Mechanism

In rare situations where a stable and reliable index price cannot be obtained—such as during exchange outages or severe data distortions—AZX activates a **Latest Transaction Price Protection** mechanism.

Under this mechanism:
- The mark price temporarily references the most recent contract transaction price
- A bounded adjustment range is applied to prevent abrupt jumps
- Risk calculations can continue without interruption

Once reliable index data is restored, the system automatically reverts to standard mark price calculation.

---

## Mark Price and Unrealized PnL

Traders may observe a positive or negative unrealized PnL immediately after order execution. This occurs because the execution price may differ slightly from the mark price.

This behavior is normal and does not represent an immediate loss. Traders should focus on liquidation price and margin ratio rather than short-term unrealized PnL fluctuations.