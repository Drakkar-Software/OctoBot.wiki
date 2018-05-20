# Telegram interface

Cryptobot uses the Telegram interface to comunicate. With this interface, CryptoBot can:
* Show for how long CryptoBot is working
* Display the current portfolio
* Display the current open orders
* Display the profitability since CryptoBot started
* Display CryptoBot's understanding of the market and its risk parameter
* Changes CryptoBot's current risk
* Stop CryptoBot

# Telegram service configuration

## Create your bot
See tutorial on [telegram website](https://core.telegram.org/bots#6-botfather)

## Configuration
Add in **config/config.json** in the services key :
```json
"telegram": {
       "chat_id": "YOUR_CHAT_ID",
       "token": "YOUR_BOT_TOKEN"
   }
```
**Exemple:**
```
"services": {
   "a service": {
       ...
   },
   "telegram": {
       "chat_id": "YOUR_CHAT_ID",
       "token": "YOUR_BOT_TOKEN"
   },
   "another service": {
       ...
   }
}
```

### Token
Get the token in the chat with the botfather and add it to services config

### Chat id
Send a message to your bot and go to this url https://api.telegram.org/botXXX:YYYY/getUpdates with XXX:YYYY replaced by your bot's token.

Search for: 
```
chat:
    id: XXXXXXXXX
```
Add this id to the telegram service configuration.