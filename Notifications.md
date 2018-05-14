## Types
Open your **config/config.json** file and edit this configuration : 
```json
"notification":{
  "enabled": true,
  "type": 1
}
```

### By Mail
Open your **config/config.json** file and set the type value (in the previous json code) : 
```
"type": 1
```
Open your **config/config.json** file and add & complete this json code : 
```
"service":{
  "mail": {
    "gmail_user": YOUR_GMAIL_ID,
    "gmail_password": YOUR_GMAIL_PWD,
    "mail_dest": YOUR_DESTINATION_MAIL
  }
}
```