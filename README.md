> **Note**  
> This documentation describes the mechanics and risks of AZX perpetual futures.  
> It is intended for educational purposes and does not constitute financial advice.

# Introduction

AZX is a decentralized perpetual futures exchange designed to deliver high-performance derivatives trading with transparent pricing and robust risk management. The platform supports perpetual contracts without expiration, allowing traders to maintain leveraged long or short positions indefinitely, subject to margin requirements and funding payments.

AZX is built to balance execution efficiency, fair price discovery, and systemic resilience. To achieve this, the protocol integrates a comprehensive trading and risk framework that includes advanced order execution logic, a fair price marking system, tiered margin requirements, liquidation safeguards, an insurance fund, and an auto-deleveraging mechanism.

Unlike spot markets, perpetual futures introduce additional risks related to leverage, margin usage, and liquidation. AZX addresses these risks by separating execution prices from risk evaluation prices and by applying conservative, transparent rules for margin and liquidation. All critical risk checks—including unrealized profit and loss (PnL), margin sufficiency, and liquidation triggers—are based on the mark price rather than the last traded price.

This documentation serves as the authoritative reference for the AZX perpetual trading system. It explains how orders are executed, how prices are determined, how margin and liquidation work, and how system-level safeguards operate during extreme market conditions. Traders are strongly encouraged to read and understand this documentation before engaging in leveraged trading on AZX.

The AZX trading interface is accessible at:

**https://app.azverse.xyz**