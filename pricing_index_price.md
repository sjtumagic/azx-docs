# Index Price

The index price represents the aggregated fair market value of an underlying asset across the global spot market. It is one of the most important reference prices in perpetual futures trading and serves as the foundation for mark price calculation on AZX.

By relying on multiple external price sources, the index price reduces the impact of manipulation, abnormal trades, or liquidity issues on any single exchange.

---

## Purpose of the Index Price

The index price is used to:

- Anchor the mark price of perpetual contracts
- Reduce the influence of localized market volatility
- Prevent a single venue from disproportionately affecting liquidation outcomes
- Provide a neutral and widely recognized market reference price

---

## Index Price Construction

The index price is calculated using spot prices sourced from multiple major exchanges. Each exchange contributes to the index price based on its relative trading activity.

Two primary variables are used in the calculation:

1. **Spot Price**  
The real-time trading price of the asset on each included exchange.

2. **Exchange Weight**  
The weighting assigned to each exchange, determined by its 24-hour trading volume.

Exchanges with higher trading volume exert greater influence on the final index value.

---

## Index Price Formula

**Index Price = Σ (Spot Price × Exchange Weight)**

Where:

**Exchange Weight**  
= Exchange 24-hour Trading Volume ÷ Total Trading Volume Across All Included Exchanges

---

## Example Index Price Calculation

Assume the following BTC spot prices and volume weights:

| Exchange | Trading Pair | Spot Price (USDT) | Weight |
|--------|--------------|-------------------|--------|
| AZX | BTC/USDT | 100,000 | 20% |
| Exchange B | BTC/USDT | 100,100 | 20% |
| Exchange C | BTC/USDT | 100,200 | 15% |
| Exchange D | BTC/USDT | 99,900 | 10% |
| Exchange E | BTC/USDT | 100,050 | 35% |

The index price is calculated as:

(100,000 × 20%)  
+ (100,100 × 20%)  
+ (100,200 × 15%)  
+ (99,900 × 10%)  
+ (100,050 × 35%)

= **100,057.5 USDT**

---

## Manipulation Resistance

Because the index price aggregates prices across multiple high-liquidity exchanges, it significantly reduces:

- The impact of single-exchange price manipulation
- The effect of temporary liquidity shortages
- The likelihood of abnormal price spikes affecting liquidation logic

This design ensures that risk calculations remain fair and stable under varying market conditions.