# TradingView webhook
_**Warning**: this page is only for OctoBot version >= 0.4.0_
## TradingView account
- Create an account at https://www.tradingview.com (join for free button)
- Start the pro trial by clicking on ![start-free-trial-button](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/tradingview-go-pro-trial-button.png)
- Add your credit card or paypal account to validate your trial account and click on ![start-trial-button](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/tradingview-start-trial-button.png)

Your account is now ready to be used with OctoBot !

## Create an alert
- Go to the right menu and click on the alert button ![alert-menu-button](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/tradingview-alert-menu.png)
- Create a new alert with ![create-alert-button](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/tradingview-add-alert-button.png)
- Choose the condition : an indicator cross, a price drop, whatever you want
- Add your OctoBot webhook as the following screenshot. You can find OctoBot's webhook url in OctoBot's starting logs if you activated TradingView Service tentacle. (Should be an url like http://XXXXXXXX.ngrok.io/webhook/trading_view)
![set-webhook-url](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/tradingview-alert-webhook-url.png)
- Set the alert message to 
```
EXCHANGE={{exchange}}
EXCHANGE={{ticker}}
SIGNAL=BUY
```
if it's a buy signal


OR
```
EXCHANGE={{exchange}}
EXCHANGE={{ticker}}
SIGNAL=SELL
```
if it's a sell signal

![alert-message](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/tradingview-alert-message.png)
