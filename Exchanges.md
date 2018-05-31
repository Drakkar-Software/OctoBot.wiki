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

You can check available exchanges [here](https://github.com/ccxt/ccxt/wiki/Exchange-Markets)

## Octobot official supported exchanges
* Binance (REST & Websocket) -> 100%
* Bitfinex (testing...) -> 0%
* Bittrex (testing...) -> 0%