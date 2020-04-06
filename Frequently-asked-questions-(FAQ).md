# Frequently asked questions

## Why is my OctoBot not creating orders ?
Before creating any order (using trading simulator or real trading), OctoBot asks the exchange for its minimal (and maximal) requirements for any order. When creating an order (following a buy or sell signal), these order requirements are checked. If the order is not complient, it will not be pushed to the exchange.

The most common case of signals without created orders is when there is **not enough funds** of the required asset to proceed with an order. 

Example: not enough **USD** to buy BTC for a BTC/**USD** **buy** signal.

## 