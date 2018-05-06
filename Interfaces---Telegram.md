# Interfaces - Telegram
## Create your bot
See tutorial in [telegram website](https://core.telegram.org/bots#6-botfather)

## Configuration
### Token
Get the token in the chat with the botfather and add it to services config

### Chat id
Send a message to your bot and go to this url https://api.telegram.org/botXXX:YYYY/getUpdates with XXX:YYYY replaced by your bot token.
Search : 
```
chat:
    id: XXXXXXXXX
```
Add this id to the telegram service config.