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
| Binance | 100%  | 100% | 100% | 100% (+ user feed) | yes |
| Bitfinex | 30%  | 0% | 40% | 100% | - |
| Bittrex | 10%  | 0% | 20% | 100% | -|
| Coinbase Pro| 0%  | 0% | 0% | 100% | -|
| Kraken | 0%  | 100% | 100% | 100% | yes |
| Poloniex | 0%  | 0% | 0% | 100% | -|
| Cryptopia| 0%  | 0% | 0% | 100% | -|
| Bitmex| 0%  | 100% | 10% | 50% | - |
| Bithumb | 0%  | 0% | 0% | 0% | - |
| HitBTC | 0%  | 0% | 0% | 0% | - |
| Huobi | 0%  | 0% | 0% | 0% | - |
| Kucoin | 0%  | 0% | 0% | 0% | - |
| OKEX | 0%  | 0% | 0% | 0% | - |
| ZB.COM | 0%  | 0% | 0% | 0% | - |
| Bit-Z | 0%  | 0% | 0% | 0% | - |

**Supported techologies** : 

*REST* : **slow** and **limited** requests

*Websocket* : **high speed** and **no limit**

If you want use another exchange available [here](https://github.com/ccxt/ccxt/wiki/Exchange-Markets), the REST interface should work but **it's at your own risk**.

For simulable only exchanges, see the "Exchange Simulated" section below.

## Exchange simulated
To use the Exchange Simulated feature of the Octobot, you need to specifiy a [*trader simulator*](https://github.com/Drakkar-Software/OctoBot/wiki/Simulator) config.

Moreover, to choose which exchange you want to simulate trade you also need to specify it into the *exchanges* configuration part described above.