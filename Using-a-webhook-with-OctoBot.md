## ***This page is not maintained anymore, please have a look at [octobot docs](https://docs.octobot.online/pages/Using-a-webhook-with-OctoBot.html)***

# Using a webhook with OctoBot
_**Warning**: this page is only for OctoBot version >= 0.4.0_

There are many ways to wake your OctoBot up and make it do something, one of them is using a webhook. With a webhook, you can automatically send messages to your OctoBot from any website supporting this system. https://www.tradingview.com is one of them.

In order to be able to receive the webhook's message, OctoBot has to expose an API to the web, for this it uses https://ngrok.com/ that acts as a secure intermediary between the internet and your OctoBot.

## Setting up your OctoBot's webhook
1. In OctoBot configuration, add the webhook service.
2. To get your OctoBot's webhook address (the url other websites will use to send messages to your OctoBot), create an account on https://ngrok.com/ and enter your ngrok token into your webhook service configuration.
3. Activate a tentacle using a webhook service (like the trading view signals trading mode).
4. Restart your OctoBot.
5. The webhook address will be displayed on your OctoBot configuration and printed in your logs.
![webhook and tradingview config](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/webhook_config.jpg)
![webhook log](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/webhook_log.jpg)
## About ngrok.com
You can use ngrok with a free account, the only drawback of having a free version is that your webhoob address will change at every OctoBot restart, you will have to update it on your message sender (like https://www.tradingview.com)