# Twitter interface

CryptoBot uses the Twitter interface for the following purposes:
* Publishing market evaluations and current orders with their status
* Monitoring Twitter accounts given in TwitterNewsEvaluator.json configuration and enable the social evaluator **TwitterNewsEvaluator**

# Twitter interface configuration

Add in config/config.json in the services key :
```json
"twitter": {
       "api-key": "YOUR_TWITTER_API_KEY",
       "api-secret": "YOUR_TWITTER_API_SECRET",
       "access-token": "YOUR_TWITTER_ACCESS_TOKEN",
       "access-token-secret": "YOUR_TWITTER_ACCESS_TOKEN_SECRET"
   },
```
**Exemple:**
```
"services": {
   "a service": {
       ...
   },
   "twitter": {
       "api-key": "YOUR_TWITTER_API_KEY",
       "api-secret": "YOUR_TWITTER_API_SECRET",
       "access-token": "YOUR_TWITTER_ACCESS_TOKEN",
       "access-token-secret": "YOUR_TWITTER_ACCESS_TOKEN_SECRET"
   },
   "an other service": {
       ...
   },
}
```
All those information can be found after creating a Twitter App.
* Login on your Twitter account if you are not already
* [Generate a Twitter App to your Twitter account if you don't already have one](https://apps.twitter.com/)
* In this app page, go to the **Keys and Access Tokens** tab:
* Find **api-key** and **api-secret** in **Consumer Key** and **Consumer Secret**
* Find **access-token** and **access-token-secret** in **Access Token** and **Access Token Secret**
