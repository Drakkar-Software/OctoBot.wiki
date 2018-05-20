# Simulator

CryptoBot can be used in a simulation mode. In this mode, whether there is a real trading mode enabled or not, CryptoBot will simulate trades using the exact same data as with the real trading mode. Real traders and trader_simulators are idependant.

The only difference with a real trader is in the available portfolio that is to be set in the **config/config.json** file. This portfolio will be managed by CryptoBot and simulated orders will be using these available cryptocurrencies as a basis. The trader simulator will use the exchanges' last trades to figure out if the current orders would have been filled or not. If they would have been filled, the current simulated portfolio is updated accordingly

## Setup the trader_simulator

Create in **config/config.json** the trader_simulator key :
```json
"trader_simulator":{
  "enabled": true,
  "risk": 0.5,
  "starting_portfolio": {
    "BTC": 10,
    "USDT": 1000
  }
}
```
### Enabled
Set **enabled** to true to start a trader simulator when starting CryptoBot. A trader simulator can be running with a real trader in a single CryptoBot, the only difference between them will be the amount of available cryptocurrencies.

### Starting portfolio
This is the imaginary portfolio given to the trader simulator to create its orders with. It can contain any amount of any cryptocurrency. If these cryptocurrencies are in the **crypto_currencies** configuration, they will be traded as if they were from a real portfolio.

## Real trader
Additionally to the simulated trading system, a real trader is available in CryptoBot.

[Here is the article describing the real trader feature of CryptoBot](https://github.com/Trading-Bot/CryptoBot/wiki/Trader)