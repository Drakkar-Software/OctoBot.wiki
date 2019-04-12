OctoBot configuration is located in two files:
* **config.json** is the global configuration file, mostly used to setup the bot exchanges credentials, cryptocurrency pairs, interfaces and the trading risk
* **tentacles/Evaluator/evaluator_config.json** defines the evaluators and strategies toolkit that the bot is allowed to use. This file is automatically pre-filled when [installing tentacles](https://github.com/Drakkar-Software/OctoBot/wiki/Tentacle-Manager) with OctoBot and when using the configuration web interface.
* **tentacles/Trading/trading_config.json** defines the trade mode that the bot will use. This file is automatically pre-filled when [installing tentacles](https://github.com/Drakkar-Software/OctoBot/wiki/Tentacle-Manager) with OctoBot and when using the configuration web interface.

OctoBot's web interface allows to easily edit the configuration, however, it is also possible to manually edit configuration files. Please be careful when manually editing them or OctoBot won't be able to read them and wont start. Json file are readable and editable using any text editor.
```
ERROR    root <class 'Exception'>: Error when load config
```
This will appear when a configuration file is not a json valid file.
# Global configuration

**config.json** is the technical configuration file of OctoBot, an example is available in **config/default_config.json**. 

To start with OctoBot, use **default_config.json** as an example for your **config.json** (copy **default_config.json** into OctoBot's **root folder** and rename the copy into **config.json**). This operation is automatically done when using [OctoBot's installation procedure](https://github.com/Drakkar-Software/OctoBot/wiki/Installation#instructions).

## Exchanges
![exchanges](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/exchanges.jpg)
Once you have your own **config.json** file, to start using OctoBot, you will just need to add your exchange credentials. 
```json
"exchanges": {
    "EXCHANGE_NAME": {
      "api-key": "",
      "api-secret": "",
      "web-socket": true
    }
  },
```
[Here is the wiki page helping to setup an exchange for OctoBot](https://github.com/Drakkar-Software/OctoBot/wiki/Exchanges)

## CryptoCurrencies
![currencies](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/currencies.jpg)

OctoBot will trade all the cryptocurrencies listed in its configuration. To tell which cryptocurrencies to trade, add the currency in the **crypto-currencies** section in **config.json**.

Examples:
```json
"crypto-currencies":{
    "Bitcoin": {
      "pairs" : ["BTC/USDT"]
    }
  }
```
OctoBot trading only Bitcoin against USDT
```json
"crypto-currencies":{
    "Bitcoin": {
      "pairs" : ["BTC/USDT"]
    },
    "Ethereum": {
      "pairs" : ["ETH/USDT"]
    },
    "NEO": {
      "pairs" : ["NEO/BTC", "NEO/ETH"]
    }
  },
```
OctoBot trading Bitcoin and Ethereum against USDT as well as NEO against BTC and ETH

### Wildcard
To tell OctoBot to trade all BTC trading pairs (with BTC as a quote asset), use the wildcard "*" instead of a list for "pairs":
```json
"crypto-currencies":{
    "Bitcoin": {
      "pairs" : "*",
      "quote": "BTC"
    }
 },
```
A "quote" is required to specify the name of the currency to trade with.

## Interfaces

![services](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/services.jpg)

Interfaces are all defined in **config.json** in the **services** section.

[Here are the details on how to setup OctoBot's interfaces.](https://github.com/Drakkar-Software/OctoBot/wiki/Interfaces)

## Trading and Risk parameter
OctoBot can process two types of trading:
* Real trading using your exchanges' portfolio.
[Here are the details on how to setup a trader.](https://github.com/Drakkar-Software/OctoBot/wiki/Trader)
* Simulated trading using any imaginary portfolio.
[Here are the details on how to setup a trader simulator.](https://github.com/Drakkar-Software/OctoBot/wiki/Simulator)

![trading](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/trading.jpg)

Any type of trading has its **risk** parameter. It is a parameter defining the behavior of the trader, similarly to a real human trader. [This **risk** parameter is described here](https://github.com/Drakkar-Software/OctoBot/wiki/Trader#risk)


# Evaluator and trading configuration

![trading_modes](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/trading_modes.jpg)

**tentacles/Evaluator/evaluator_config.json** and **tentacles/Trading/trading_config.json** are configuration files telling OctoBot which evaluators, strategies and trading modes to use. It is automatically kept updated after each [Tentacle Manager](https://github.com/Drakkar-Software/OctoBot/wiki/Tentacle-Manager) usage.

An example of **tentacles/Evaluator/evaluator_config.json** is available in the **config** folder: **config/default_evaluator_config.json**.

When using OctoBot's [Tentacle Manager](https://github.com/Drakkar-Software/OctoBot/wiki/Tentacle-Manager), **default_evaluator_config.json** is automatically used to enable default evaluators configuration when no configuration is already available for a given evaluator. The same process is used for trading_config.

By default, new evaluatuators are not used (set to "false") if not defined otherwise in **config/default_evaluator_config.json**.

![evaluators](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/evaluators.jpg)

Example of **evaluator_config.json**:
```json
{
  "RSIMomentumEvaluator": true,
  "DoubleMovingAverageTrendEvaluator": true,
  "BBMomentumEvaluator": true,
  "MACDMomentumEvaluator": true,
  "CandlePatternMomentumEvaluator": false,
  "ADXMomentumEvaluator": true,


  "InstantFluctuationsEvaluator": true,


  "TwitterNewsEvaluator": true,
  "RedditForumEvaluator": false,
  "GoogleTrendStatsEvaluator": true,


  "TempFullMixedStrategiesEvaluator": true,
  "InstantSocialReactionMixedStrategiesEvaluator": false
}
```
* Here, the first part is about technical analysis evaluators: they are all activated except for the **CandlePatternMomentumEvaluator**. This means that any technical evaluator of these types (except **CandlePatternMomentumEvaluator**) will be used by OctoBot. 
* Second part contains only **InstantFluctuationsEvaluator**, OctoBot will then take real time market moves into account using **InstantFluctuationsEvaluator** only.
* Third part is the social evaluation. Here OctoBot will look at Twitter using **TwitterNewsEvaluator** (this requires that the [Twitter interface](https://github.com/Drakkar-Software/OctoBot/wiki/Twitter-interface) is setup correctly) and google stats using **GoogleTrendStatsEvaluator**. However, OctoBot will not look a reddit (```"RedditForumEvaluator": false```), therefore a [Reddit interface](https://github.com/Drakkar-Software/OctoBot/wiki/Reddit-interface) configuration is not necessary.
* Last part are the strategies to use. Here only one strategy out of two is to be used by OctoBot: **TempFullMixedStrategiesEvaluator**.

Any setting also applies to subclasses of these evaluators. For example if you add an evaluator extending **ADXMomentumEvaluator**, ```"ADXMomentumEvaluator": true``` will tell OctoBot to use the **most advanced ADXMomentumEvaluator** available: if you evaluator extends **ADXMomentumEvaluator**, your evaluator will be considered more advanced than the **basic ADXMomentumEvaluator** and OctoBot will use it. See the  [Customize your OctoBot page](https://github.com/Drakkar-Software/OctoBot/wiki/Customize-your-OctoBot) to learn how to add elements to your OctoBot.

This is valid for any evaluator and strategy.

Please note that any evaluator or strategy that doesn't extend an element in **evaluator_config.json** has to be added to this file otherwise will be ignored by OctoBot.


# Specific evaluator configuration

Specific evaluator configuration are the only configuration pieces that are not yet supported by OctBot's web interface. It is currently only possible to edit these manually using a text editor for JSON files. It should however be very rare to have to edit these files.

Evaluators might require a specific configuration to work properly. Evaluator specific configurations are located in the **tentacles/Evaluator/Evaluator_type/config** folder. **Evaluator_type** is the type of the evaluator (ex: **Social**, **TA**, **Strategies**, etc ...)

Evaluator specific configuration files are named after the name of the evaluator's class (ex: **GoogleTrendStatsEvaluator.json**). Here are examples of configurations of such evaluators:

## GoogleTrendStatsEvaluator
```json
{
  "refresh_rate_seconds" : 86400,
  "relevant_history_months" : 3
}
```
* **refresh_rate_seconds** is the refresh rate of the evaluation
* **relevant_history_months** is the number of months to look back to get google trends history (for now works only with 1 or 3)

## RedditForumEvaluator
```json
{
  "subreddits" : {
    "Bitcoin": ["Bitcoin"],
    "Ethereum": ["ethereum"],
    "Neo": ["NEO","Neotrader"]
  }
}
```
* **subreddits** is the list of subreddits related to a cryptocurrency

## TwitterNewsEvaluator
```json
{
  "accounts" : {
    "Bitcoin": ["RedditBTC","BTCFoundation"],
    "Ethereum": ["ethereum","VitalikButerin"],
    "Neo": ["NEO_Blockchain","NEOnewstoday","NEO_council","neotogas","NEO_DevCon","RedditBTC","neonexchange","dahongfei"]
  },
  "hashtags" : {
    "Bitcoin": ["bitcoin","btc"],
    "Ethereum": ["Ethereum"],
    "Neo": ["neo"]
  }
}
```
* **accounts** is the list of Twitter accounts related to a cryptocurrency: any post from these accounts will have a heavy influance on **TwitterNewsEvaluator**'s evaluation
* **hashtags** is the list of Twitter hashtags related to a cryptocurrency: any post from these accounts will have a light influance on **TwitterNewsEvaluator**'s evaluation