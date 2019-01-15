# Notifier interface

OctoBot uses the ['notifiers'](https://github.com/notifiers/notifiers) library interface to tell about its evaluations of the market and the state of its orders with various [providers](https://github.com/notifiers/notifiers#supported-providers).

# Gmail service configuration

Add in config/config.json in the services key :
```json
"gmail": {
       "user": "YOUR_GMAIL_USERNAME",
       "password": "YOUR_GMAIL_PASSWORD",
       "to": "YOUR_MAIL_DESTINATION_ADDRESS"
   }
```
**Exemple:**
```
"services": {
   "a service": {
       ...
   },
   "gmail": {
       "user": "YOUR_GMAIL_USERNAME",
       "password": "YOUR_GMAIL_PASSWORD",
       "to": "YOUR_MAIL_DESTINATION_ADDRESS"
   },
   "another service": {
       ...
   }
}
```
* **user** is your usual gmail username
* **password** is your usual gmail password
* **to** is the email address you want to send notification emails to

The differents providers are available and described [here](https://notifiers.readthedocs.io/en/latest/providers/index.html)