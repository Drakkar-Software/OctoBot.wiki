# Telegram interface

OctoBot uses the Telegram interface to comunicate. With this interface, OctoBot can:
* Show for how long OctoBot is working
* Display the current portfolio
* Display the current open orders
* Display the profitability since OctoBot started
* Display OctoBot's understanding of the market and its risk parameter
* Changes OctoBot's current risk
* Stop OctoBot
* Trigger emergency trades

And much more.

To know the full command list, use the **/help** command

# Telegram service configuration

## Create your bot
See tutorial on [telegram website](https://core.telegram.org/bots#6-botfather)

## Configuration
Add in **user/config.json** in the services key :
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
Get the token in the chat with **botfather** and add it to services config

### Chat id
Send a message to your bot and go to this url https://api.telegram.org/botXXX:YYYY/getUpdates with XXX:YYYY replaced by your bot's token.

Search for: 
```
chat:
    id: XXXXXXXXX
```
Add this id to the telegram service configuration.

## Allow your bot to listen to telegram groups

OctoBot can receive messages (trade signals for example) from Telegram groups. 

When invited in a Telegram group, OctoBot will never talk in this group but will listen to the chat. Using this feature, it is possible to process **telegram signals** in OctoBot.

In order to be able to read group messages, your telegram bot must have its **privacy mode** **disabled**.
To disable it:
* say ```/setprivacy``` to **botfather**
* **botfather** replies: *Choose a bot to change group messages settings.*
* enter the name of your bot
* **botfather** gives information about privacy mode and your bot's privacy setting
* enter ```Disable```

Your OctoBot is now able to read any group message.

## Troubleshooting

```Chat not found``` If OctoBot is producing this you get this error, it means that your [chat-id](https://github.com/Drakkar-Software/OctoBot/wiki/Telegram-interface#chat-id) is not set correctly. With an incorrect chat-id, OctoBot is able to read and reply commands but can't push messages by itself.