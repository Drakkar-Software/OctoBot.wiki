# Simulator

CryptoBot can be used in a simulation mode. In this mode, whether there is a real trading mode enabled or not, CryptoBot will simulate trades using the exact same data as with the real trading mode. Real traders and trader_simulators are idependant.

The only difference is the available portfolio at CryptoBot statup that is to be set in the **config/config.json** file. This portfolio will be managed by CryptoBot and simulated orders will be using these available cryptocurrencies as a basis. The trader simulator will use the exchanges' last trades to figure out if the current orders would have been filled or not. If they would have been filled, the current simulated portfolio is updated accordingly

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
Set **enabled** to true to start a trader simulator when starting CryptoBot. A trader simulator can be running with a real trader in a single CryptoBot, the only difference between them will then be the amount of available cryptocurrencies.

### Starting portfolio
This is the imaginary portfolio given to the trader simulator to create its orders with. It can contain any amount of any cryptocurrency. If these cryptocurrencies are in the **crypto_currencies** configuration, they will be traded as if they were from a real portfolio.