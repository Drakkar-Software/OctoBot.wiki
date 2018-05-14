# Exchanges
In **config/config.json**, find this lines:
```
"exchanges": {
...
}
```
Edit this line adding the exchange you want to use. 

Example with binance :
```
"exchanges": {
    "binance": {
        "api-key": "YOUR_BINANCE_API_KEY",
        "api-secret": "YOUR_BINANCE_API_SECRET"
    }
  },
```
You can check available exchanges [here](https://github.com/ccxt/ccxt/wiki/Exchange-Markets)