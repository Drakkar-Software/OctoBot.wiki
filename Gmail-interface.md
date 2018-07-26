# Gmail interface

OctoBot uses the Gmail interface to tell about its evaluations of the market and the state of its orders.

# Gmail service configuration

Add in config/config.json in the services key :
```json
"gmail": {
       "gmail-user": "YOUR_GMAIL_USERNAME",
       "gmail-password": "YOUR_GMAIL_PASSWORD",
       "mail-dest": "YOUR_MAIL_DESTINATION_ADDRESS"
   }
```
**Exemple:**
```
"services": {
   "a service": {
       ...
   },
   "gmail": {
       "gmail-user": "YOUR_GMAIL_USERNAME",
       "gmail-password": "YOUR_GMAIL_PASSWORD",
       "mail-dest": "YOUR_MAIL_DESTINATION_ADDRESS"
   },
   "another service": {
       ...
   }
}
```
* **gmail-user** is your usual gmail username
* **gmail-password** is your usual gmail password
* **mail-dest** is the email address you want to send notification emails to