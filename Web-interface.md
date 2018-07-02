# Web interface

OctoBot provides a web interface for the following purposes:
* Getting the evaluation history of any studied market as well as its prices
* Getting the value of the current portfolios
* Getting the content of the current portfolios

# Web service configuration

Add in **config/config.json** in the services key :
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


**You can now start the Octobot with the web interface by adding `--web` to your starting command.**