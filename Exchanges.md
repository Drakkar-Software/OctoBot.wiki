# Exchanges
## Automated configuration
You can configure OctoBot's exchanges using the [web interface](https://github.com/Drakkar-Software/OctoBot/wiki/Web-interface) **configuration** tab.

## Manual configuration
In **config/config.json**, find this lines:
```
"exchanges": {
...
}
```
Edit this lines and add the exchange(s) you want to use. 

If you are manually adding exchanges in you **config.json** file, you need to **encrypt your exchange keys**, to do this [start the bot](https://github.com/Drakkar-Software/OctoBot/wiki/Usage#start-the-bot) with option **--encrypter** like below :
```bash
python start.py --encrypter
```

And copy and paste your api-key and api-secret to your configuration file (see example below).

Example with binance :
```
"exchanges": {
    "binance": {
        "api-key": "YOUR_BINANCE_API_KEY_ENCRYPTED",
        "api-secret": "YOUR_BINANCE_API_SECRET_ENCRYPTED",
        "web-socket": true
    }
  },
```
* ***api-key*** is your exchange account API key
* ***api-secret*** is your exchange account API secret
* ***web-socket*** is a setting telling OctoBot wether or not to try to use websockets interfaces (websockets are used to get close to real-time data update but it's using more bandwidth). Moreover, RealTime evaluators are much better with websockets enabled.

## Octobot officially supported exchanges
|   Exchange    |      REST     |    Websocket  | Internal tests|   Simulable   |   Community tested   |
| :-----------: | :-----------: | :-----------: | :-----------: | :-----------: | :------------------: |
| Binance | 100%  | 100% | 100% | 100% | yes |
| Kucoin | 100%  | 0% | 100% | 100% | yes |
| Coinbase Pro| 100%  | 0% | 100% | 100% | -|
| Bitfinex | 75%  | 0% | 50% | 100% | - |
| Kraken | 75%  | 0% | 20% | 100% | yes |
| Bittrex | 75%  | 0% | 50% | 100% | -|
| Bitmex| 75%  | 30% | 20% | 90% | - |
| COSS | 75%  | 0% | 0% | 100% | yes |
| Bitstamp | 10%  | 0% | 0% | 100% | - |
| OKEX | 10%  | 0% | 0% | 100% | - |
| Poloniex | 0%  | 0% | 0% | 100% | -|
| Cryptopia| 0%  | 0% | 0% | 100% | -|

**Supported techologies** : 

*REST* : **slow** and **limited** requests

*Websocket* : **high speed** and **no limit**

If you want use any exchange that is available [here](https://github.com/ccxt/ccxt/wiki/Exchange-Markets), the REST interface should work but **it's at your own risk** since we did not test it yet.

For simulable only exchanges, see the "Simulated exchange" section below.

## Simulated exchange
To use the Simulated exchange feature of the Octobot, you have to specifiy a [*trader simulator*](https://github.com/Drakkar-Software/OctoBot/wiki/Simulator) configuration.
To use an exchange in simulation only, you also have to specify its configuration as described above. For most exchanges,  API credentials are not required in simulation mode, adding the exchange with default values is enough. 