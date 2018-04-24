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

## Use twitter service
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

## Use gmail notification service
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