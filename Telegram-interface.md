# Telegram interface

OctoBot uses the Telegram interface to comunicate. With this interface, OctoBot can:
* Show for how long OctoBot is working
* Display the current portfolio
* Display the current open orders
* Display the profitability since OctoBot started
* Display OctoBot's understanding of the market and its risk parameter
* Changes OctoBot's current risk
* Stop OctoBot

# Telegram service configuration

## Create your bot
See tutorial on [telegram website](https://core.telegram.org/bots#6-botfather)

## Configuration
Add in **config/config.json** in the services key :
```json
"telegram": {
       "chat-id": "YOUR_CHAT_ID",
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
       "chat-id": "YOUR_CHAT_ID",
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