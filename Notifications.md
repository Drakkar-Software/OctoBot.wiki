## Notifications
When notifications are enabled, OctoBot will create notifications on all the given medias. These notifications contain the current evaluations of monitored markets as well as created, filled and cancelled orders.

Different types of notifications are available, it is possible to use any of them, or even all of them.

## Types of notifications
Open your **config/config.json** file and edit this configuration : 
```json
"notification":{
  "global_info": true,
  "price_alerts": false,
  "trades": true,
  "notification_type": [1]
}
```
* Set **global_info** to **true** to tell OctoBot to send general notifications like a startup message or a shutdown message.
* Set **price_alerts** to **true** to tell OctoBot to send notifications when a price movement is detected and is triggering a new market state.
* Set **trades** to **true** to tell OctoBot to send notifications when an order is created, filled or cancelled.

Add notifications types to **notification_type** to tell which type of notification OctoBot should use. It is possible to have more than one type at the same time, in this case add a "**,**" between types. 

example:
```json
"notification_type": [1,2]
```
### By Mail
Open your **config/config.json** file and enter the notification type value **1** : 
```json
"notification_type": [1]
```
Mail notifications use the Mailing service Gmail. [See Gmail service configuration wiki](https://github.com/Drakkar-Software/OctoBot/wiki/Gmail-Interface)

### On Twitter
Open your **config/config.json** file and set the notification type value **2** : 
```json
"notification_type": [2]
```
Twitter notifications use the Twitter service. [See Twitter service configuration wiki](https://github.com/Drakkar-Software/OctoBot/wiki/Twitter-Interface)

### On Telegram
Open your **config/config.json** file and set the notification type value **3** : 
```json
"notification_type": [3]
```
Telegram notifications use the Telegram service. [See Telegram service configuration wiki](https://github.com/Drakkar-Software/OctoBot/wiki/Telegram-interface)