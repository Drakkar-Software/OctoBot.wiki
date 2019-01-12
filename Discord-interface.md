# Discord interface
**CURRENTLY ON DEVELOPMENT**

OctoBot uses the Discord interface to post alerts in a discord chat.

# Discord service configuration

Add in **config/config.json** in the services key :
```json
"discord": {
       "token": "YOUR_BOT_TOKEN",
       "channel_id": "YOUR_CHANNEL_ID"
   }
```
**Exemple:**
```
"services": {
   "a service": {
       ...
   },
   "discord": {
       "token": "YOUR_BOT_TOKEN",
       "channel_id": "YOUR_CHANNEL_ID"
   },
   "another service": {
       ...
   }
}
```
All the information can be found [here](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token) to create a Discord bot.