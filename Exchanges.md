# Exchanges
In **config/config.json**, find this lines:
```
"exchanges": {
...
}
```
Edit this lines and add the exchange(s) you want to use. 

Example with binance :
```
"exchanges": {
    "binance": {
        "api-key": "YOUR_BINANCE_API_KEY",
        "api-secret": "YOUR_BINANCE_API_SECRET",
        "web-socket": true
    }
  },
```
* ***api-key*** is your exchange account API key
* ***api-secret*** is your exchange account API secret
* ***web-socket*** is a setting telling OctoBot wether or not to try to use websockets interfaces (websockets are used to get close to real-time data update but it's using more bandwidth). Moreover, RealTime evaluators are much better with websockets enabled.

## Octobot official supported exchanges
**Full support**
* Binance (REST & Websocket) -> 100%

**Currently testing**
* Bitfinex (testing...) -> 0%
* Bittrex (testing...) -> 0%

**Future**
* GDAX -> 0%
* Kucoin -> 0%
* Kraken -> 0%

If you want use another exchange available [here](https://github.com/ccxt/ccxt/wiki/Exchange-Markets) and not listed before **it's at your own risk**.