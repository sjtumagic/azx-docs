# Profit and Loss (PnL)

Profit and Loss (PnL) measures the financial outcome of trading activity on AZX. PnL is divided into unrealized PnL and realized PnL, each serving a different role in position tracking and risk management.

---

## Unrealized PnL

Unrealized PnL represents the potential profit or loss that would occur if an open position were closed at the current mark price.

Unrealized PnL is continuously updated and depends on:
- Average entry price
- Position size
- Position direction (long or short)
- Current mark price

Unrealized PnL is used for:
- Margin ratio calculations
- Liquidation checks
- Real-time performance display

Because unrealized PnL is calculated using the mark price rather than the last traded price, it is less sensitive to short-term volatility and market manipulation.

---

## Realized PnL

Realized PnL reflects profit or loss that has already been settled. It is generated through:

- Partial or full position closures
- Funding payments credited to or debited from the position

Realized PnL is applied immediately to the user’s account balance once it occurs.

---

## Partial Position Closures

When a trader closes only part of an existing position:

- The average entry price of the remaining position remains unchanged
- The system realizes the profit or loss for the closed quantity only

This behavior ensures consistent accounting and prevents artificial distortion of remaining position metrics.

---

## Average Entry Price

The average entry price represents the weighted average price at which a position was opened or increased.

---

### Formula

**Average Entry Price**  
= Total Position Value ÷ Total Contract Quantity

Where:

**Total Position Value**  
= Σ (Trade Price × Trade Quantity)

---

### Example

A trader opens a BTCUSDT perpetual position as follows:

- Buys 1 BTC at 90,000 USDT
- Buys 2 BTC at 120,000 USDT

Total Position Value  
= (1 × 90,000) + (2 × 120,000)  
= 330,000 USDT

Total Quantity  
= 3 BTC

Average Entry Price  
= 330,000 ÷ 3  
= **110,000 USDT**

---

## PnL and Position Management

PnL values directly affect margin usage, liquidation price, and risk exposure. Traders should monitor unrealized PnL alongside margin ratio and liquidation thresholds, particularly during periods of high market volatility.