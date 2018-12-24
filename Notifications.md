## Notifications
When notifications are enabled, OctoBot will create notifications on all the given medias. These notifications contain the current evaluations of monitored markets as well as created, filled and cancelled orders.

![notifications](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/notifications.jpg)

Different types of notifications are available, it is possible to use any of them, or even all of them.

## Types of notifications
Open your **config/config.json** file and edit this configuration : 
```json
"notification":{
  "global-info": true,
  "price-alerts": false,
  "trades": true,
  "notification-type": ["WebService"]
}
```
* Set **global_info** to **true** to tell OctoBot to send general notifications like a startup message or a shutdown message.
* Set **price_alerts** to **true** to tell OctoBot to send notifications when a price movement is detected and is triggering a new market state.
* Set **trades** to **true** to tell OctoBot to send notifications when an order is created, filled or cancelled.

Add notifications types to **notification_type** to tell which type of notification OctoBot should use. It is possible to have more than one type at the same time, in this case add a "**,**" between types. 

example:
```json
"notification-type": ["TelegramService", "WebService"]
```
### By Mail
Open your **config/config.json** file and enter the notification type value **GmailService** : 
```json
"notification-type": ["GmailService"]
```
### On Discord
Open your **config/config.json** file and enter the notification type value **DiscordService** : 
```json
"notification-type": ["DiscordService"]
```
Discord notifications use the Discord service. [See Discord service configuration wiki](https://github.com/Drakkar-Software/OctoBot/wiki/Discord-Interface)

### On Twitter
Open your **config/config.json** file and set the notification type value **TwitterService** : 
```json
"notification-type": ["TwitterService"]
```
Twitter notifications use the Twitter service. [See Twitter service configuration wiki](https://github.com/Drakkar-Software/OctoBot/wiki/Twitter-Interface)

### On Telegram
Open your **config/config.json** file and set the notification type value **TelegramService** : 
```json
"notification-type": ["TelegramService"]
```
Telegram notifications use the Telegram service. [See Telegram service configuration wiki](https://github.com/Drakkar-Software/OctoBot/wiki/Telegram-interface)

### On Web Interface
Open your **config/config.json** file and set the notification type value **WebService** : 
```json
"notification-type": ["WebService"]
```
Web notifications use the Web service. [See Web service configuration wiki](https://github.com/Drakkar-Software/OctoBot/wiki/Web-interface)