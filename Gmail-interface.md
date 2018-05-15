# Gmail interface

CryptoBot uses the Gmail interface to inform about its evaluations of the market and the state of its orders.

# Gmail interface configuration

Add in config/config.json in the services key :
```json
"gmail": {
       "gmail_user": "YOUR_GMAIL_USERNAME",
       "gmail_password": "YOUR_GMAIL_PASSWORD",
       "mail_dest": "YOUR_MAIL_DESTINATION_ADDRESS"
   },
```
**Exemple:**
```
"services": {
   "a service": {
       ...
   },
   "gmail": {
       "gmail_user": "YOUR_GMAIL_USERNAME",
       "gmail_password": "YOUR_GMAIL_PASSWORD",
       "mail_dest": "YOUR_MAIL_DESTINATION_ADDRESS"
   },
   "another service": {
       ...
   },
}
```
* **gmail_user** is your usual gmail username
* **gmail_password** is your usual gmail password
* **mail_dest** is the email address you want to send notification emails to