## Trader
Open your **config/config.json** file and edit this configuration :
```
"trader":{
  "enabled": true,
  "risk": 0.5
}
```
### Enabled
The **Enabled** parameter is to be set at **true** when CryptoBot should trade real cryptocurrencies. 

When **false** CryptoBot will never any create a real trade. This **false** value can be used to make CryptoBot only use its simulation mode on real market conditions.
### Risk
The **Risk** parameter defines the behaviour of CryptoBot in an optimism manner.

It is a value between 0 and 1:
- A low risk (closer to 0) will make CryptoBot a very safe trader with few bold moves and mostly small trades. A 0 risk bot is very optimistic (regarding its orders creation) and is expecting significative market moves.
- A high risk (closer to 1) will make CryptoBot a very active and heavy trader. A 1 risk bot is very pessimistic (regarding its orders creation) and does not expect big market moves.

## Trader simulator
Additionally to the real trading system, a trading simulator is available in CryptoBot.

[Here is the article describing the simulator feature of CryptoBot](https://github.com/Trading-Bot/CryptoBot/wiki/Simulator)