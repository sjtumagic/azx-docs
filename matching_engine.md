# Order Matching Engine

AZX uses a centralized order matching engine to process all trading activity. For each trading pair, the system maintains a unified order book that records all open buy and sell orders. The matching engine is responsible for determining execution order, trade price, and fill quantity.

The design goal of the matching engine is to ensure fairness, determinism, and transparency while maintaining high execution performance under varying market conditions.

---

## Price–Time Priority

AZX applies a price–time priority rule when matching orders.

1. **Price Priority**  
Orders offering a better price receive execution priority.  
For buy orders, higher prices have priority.  
For sell orders, lower prices have priority.

2. **Time Priority**  
When multiple orders exist at the same price level, the order that was placed earlier receives execution priority.

This model ensures that no trader can gain unfair advantage by frequently canceling and resubmitting orders at the same price.

---

## Maker and Taker Execution

When a new order is submitted, the matching engine evaluates whether it immediately matches with an existing order on the opposite side of the order book.

- If the order matches immediately, it is classified as a **taker order**.
- If the order does not match immediately and is placed into the order book, it is classified as a **maker order**.

Trades always execute at the **maker’s price**. Fee rates are determined based on whether the trader acts as a maker or a taker at the time of execution.

---

## Order Matching Process

When a taker order is received, the matching engine performs the following steps:

1. Identify the highest-priority order on the opposite side of the order book.
2. Execute the trade at the maker’s price.
3. Reduce the available quantity of both orders.
4. Continue matching until:
   - The taker order is fully filled, or
   - No further matching orders exist.

If a taker order cannot be fully filled at a single price level, it may be matched across multiple price levels.

---

## Partial Fills and Order Book Placement

If a limit order is only partially filled upon submission:
- The filled portion executes immediately.
- The remaining quantity is placed into the order book at the specified limit price.

The remaining portion retains its original timestamp for time-priority purposes.

---

## Matching Engine Integrity

The matching engine operates independently of price marking and risk evaluation systems. Execution prices are determined solely by order book interactions and do not directly affect liquidation or margin calculations, which rely on the mark price described in later sections.

This separation ensures that short-term liquidity conditions do not unfairly impact risk management outcomes.