# Web interface

![home](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/home.jpg)

OctoBot provides a web interface for the following purposes:
* Checking OctoBot's status and moves
* Interacting with OctoBot
* Configure OctoBot

# Web service configuration

Add in **user/config.json** in the services key :
```
"web": {
       "port": PORT_NUMBER_TO_RUN_WEB_SERVER_ON
   }
```
**Exemple:**
```
"services": {
   "a service": {
       ...
   },
   "web": {
       "port": PORT_NUMBER_TO_RUN_WEB_SERVER_ON
   },
   "another service": {
       ...
   }
}
```
* **port** is the port you want the web interface to be accessible from

# Protect your web interface
You can set a password to protect your web interface.
By default no password is required.