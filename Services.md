# Services

## Use a service
Create in **config/config.json** the services key :
```
"services": {
    "service_name":{
    ...
    }
}
```
## Twitter
Add in **config/config.json** in the services key :
```
"services": {
   "twitter": {
       "api-key": "YOUR_TWITTER_API_KEY",
       "api-secret": "YOUR_TWITTER_API_SECRET",
       "access-token": "YOUR_TWITTER_ACCESS_TOKEN",
       "access-token-secret": "YOUR_TWITTER_ACCESS_TOKEN_SECRET"
   }
}
```
[See Twitter configuration wiki](https://github.com/Trading-Bot/CryptoBot/wiki/Twitter-Interface)

## Gmail
Add in **config/config.json** in the services key :
```
"services": {
   "gmail": {
       "gmail_user": "YOUR_GMAIL_USERNAME",
       "gmail_password": "YOUR_GMAIL_PASSWORD",
       "mail_dest": "YOUR_MAIL_DESTINATION_ADDRESS"
   }
}
```
[See Gmail configuration wiki](https://github.com/Trading-Bot/CryptoBot/wiki/Gmail-Interface)

## Reddit 
Add in **config/config.json** in the services key :
```
"services": {
   "reddit": {
       "client_id": "YOUR_CLIENT_ID",
       "client_secret": "YOUR_CLIENT_SECRET",
       "username": "YOUR_REDDIT_USERNAME",
       "password": "YOUR_REDDIT_PASSWORD"
   }
}
```
[See Reddit configuration wiki](https://github.com/Trading-Bot/CryptoBot/wiki/Reddit-Interface)

## Telegram 
Add in **config/config.json** in the services key :
```
"services": {
   "telegram": {
       "chat_id": "YOUR_CHAT_ID",
       "token": "YOUR_BOT_TOKEN"
   }
}
```
[See Telegram configuration wiki](https://github.com/Trading-Bot/CryptoBot/wiki/Interfaces---Telegram)

## Web Interface
Add in **config/config.json** in the services key :
```
"services": {
   "web": {
       "port": PORT_NUMBER_TO_RUN_WEB_SERVER_ON
   }
}
```
[See web interface wiki](https://github.com/Trading-Bot/CryptoBot/wiki/Interfaces---Web)