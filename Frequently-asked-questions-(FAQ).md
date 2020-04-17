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

Note: In 0.3.X, when the reference market is changed during a backtesting, its value will always be 10000. This changes in 0.4.X where it takes the value in starting portfolio.

## Why is my reference market changing in backtesting ?
The reference market is automatically switched to the base of the traded pair in backtesting to compute more accurate profitability.

Example: a backtesting on ETH/**BNB** would make **BNB** the temporary reference market for this backtesting.

## Why is there no currency in the configuration currency list ?
This is an issue with the 0.3.8 and previous versions due to coinmarketcap.com recent changes in their API. It is also the reason of the ```ERROR    WebConfigurationModel Failed to get currencies list from coinmarketcap : 'data'``` error log.

The issue is fixed in in the current dev version (when [running from python](https://github.com/Drakkar-Software/OctoBot/wiki/With-Python-only)) and will be included in 0.3.9.

## How much of my exchange funds will be traded by OctoBot ?
For now, OctoBot uses all the available funds to trade. Therefore it's possible that 100% of the exchange funds on an account will be traded.

## How often will my OctoBot trade ?
It can be once in a week or 5 times a minute, this depends on the strategy your OctoBot is using. 

For example: when using the default settings, the simple mixed strategy evaluator is using the 1 hour timeframe as the shortest one. Since it's a technical evaluator based strategy, it will update every hour. In this setup, your OctoBot will create new trades every hour it sees an opportunity. There might be hours with no opportunity and no order creation.

## How to follow my OctoBot's trading activity ?
When your OctoBot places an order or has a order that is filled, it will appear on the web interface.
The web interface displays the list of open orders and the list of filled orders.

You can also receive Telegram, Twitter and soon Discord notifications on orders placement and trades. 