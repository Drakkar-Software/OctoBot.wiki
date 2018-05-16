CryptoBot configuration is located in two files in the **config** directory:
* **config.json** is the global configuration file, mostly used to setup the bot exchanges credentials, cryptocurrency pairs, interfaces and the trading risk
* **evaluator_config.json** defines the evaluators and strategies toolkit that the bot is allowed to use

For now, CryptoBot doesn't have a graphical user interface for its configuration, configuration is therefore only accessible and editable through json files, please be careful when editing them or CryptoBot won't be able to read them and wont start.
```
ERROR    root <class 'Exception'>: Error when load config
```
This will appear when a configuration file is not a json valid files.
# Global configuration

Setup in **config/config.json**, an example is available in **default_config.json**. To start with CryptoBot, use **default_config.json** as an example for your **config.json** (copy **default_config.json** and rename the copy into **config.json**).

## Exchanges
Once you have your own **config.json** file, to start using CryptoBot, you will just need to add your exchange credentials. 
```json
"exchanges": {
    "binance": {
      "api-key": "",
      "api-secret": ""
    }
  },
```
[Here is the wiki page helping to setup an exchange for CryptoBot](https://github.com/Trading-Bot/CryptoBot/wiki/Exchanges)

## CryptoCurrencies

CryptoBot will trade all the cryptocurrencies listed in its configuration. To tell which cryptocurrencies to trade, add the currency in the **crypto_currencies** section in **config.json**.
examples:
```json
"crypto_currencies":{
    "Bitcoin": {
      "pairs" : ["BTC/USDT"]
    }
  }
```
CryptoBot trading only Bitcoin against USDT
```json
"crypto_currencies":{
    "Bitcoin": {
      "pairs" : ["BTC/USDT"]
    },
    "Ethereum": {
      "pairs" : ["ETH/USDT"]
    },
    "NEO": {
      "pairs" : ["NEO/BTC","NEO/ETH"]
    }
  },
```
CryptoBot trading Bitcoin and Ethereum against USDT as well as NEO against BTC and ETH

## Interfaces
Interfaces are all defined in **config.json** in the **services** section.

[Here are the details on how to setup CryptoBot's interfaces.](https://github.com/Trading-Bot/CryptoBot/wiki/Interfaces)

## Trading and Risk parameter
CryptoBot can process two types of trading:
* Real trading using your exchanges' portfolio.
[Here are the details on how to setup a trader.](https://github.com/Trading-Bot/CryptoBot/wiki/Trader)
* Simulated trading using any imaginary portfolio.
[Here are the details on how to setup a trader simulator.](https://github.com/Trading-Bot/CryptoBot/wiki/Simulator)

Any type of trading has its **risk** parameter. It is a parameter defining the behavior of the trader, similarly to a real human trader. [This **risk** parameter is described here](https://github.com/Trading-Bot/CryptoBot/wiki/Trader#risk)
# Evaluator configuration