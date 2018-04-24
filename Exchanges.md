# Exchanges
## Alpha version exchanges configuration
Open **bot.py** file in root directory
Localize this line :
```
self.exchanges = [...]
```
Change this line with the exchange you want to use for example with binance :
```
self.exchanges = [ccxt.binance]
```
You can check available exchanges [here](https://github.com/ccxt/ccxt/wiki/Exchange-Markets)