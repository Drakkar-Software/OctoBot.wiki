# Reddit interface
OctoBot uses the Discord interface to post alerts in a discord chat.

# Discord service configuration

Add in **config/config.json** in the services key :
```json
"discord": {
       "token": "YOUR_BOT_TOKEN"
   }
```
**Exemple:**
```
"services": {
   "a service": {
       ...
   },
   "discord": {
       "token": "YOUR_BOT_TOKEN"
   },
   "another service": {
       ...
   }
}
```
All those information can be found [here](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token) to create a Discord bot.