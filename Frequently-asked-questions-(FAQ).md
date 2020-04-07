# Frequently asked questions

## Why is my OctoBot not creating orders ?
Before creating any order (using trading simulator or real trading), OctoBot asks the exchange for its minimal (and maximal) requirements for any order. When creating an order (following a buy or sell signal), these order requirements are checked. If the order is not complient, it will not be pushed to the exchange.

The most common case of signals without created orders is when there is **not enough funds** of the required asset to proceed with an order. 

Example: not enough **USD** to buy BTC for a BTC/**USD** **buy** signal.

Note: In trading simulator and backtesting modes, OctoBot uses a simulated portfolio called ```"starting-portfolio"``` that is defined in the [trading simulator configuration](https://github.com/Drakkar-Software/OctoBot/wiki/Simulator#setup-the-trader_simulator).

## How is profitability computed ?
Please have a look on the [profitabily wiki page](https://github.com/Drakkar-Software/OctoBot/wiki/Understanding-profitability)

## How to change the backtesting starting portfolio ?
Each backtesting run is using the [simulator's starting portfolio](https://github.com/Drakkar-Software/OctoBot/wiki/Simulator#starting-portfolio) as a base. 

## Why is my reference market changing in backtesting ?
The reference market is automatically switched to the base of the traded pair in backtesting to compute more accurate profitability.

Example: a backtesting on ETH/BNB would make BNB the temporary reference market for this backtesting.