# Tentacle Manager
OctBot is fully modular, so you can install any modules you want ! 


You can find in [this](https://github.com/Drakkar-Software/OctoBot-Tentacles) repository all default tentacles (modules) you can create to custom your own cryptocurrencies trader bot.

**It's very simple !**

After the [installation](https://github.com/Drakkar-Software/OctoBot/wiki/Installations) of your OctoBot, you just have to type : 
```
python start.py -p install all
```


And all the default tentacles package from this repository will be installed (and activated).

If you want to modify or disable some of them [see this wiki page](https://github.com/Drakkar-Software/OctoBot/wiki/Customize-your-OctoBot).

## Additional documentation
### Add a tentacles package
If you want to use a personal package or repository just add in your *config.json* file : 
```
"tentacles-packages": [
    "URL OR LOCAL PATH TO AN OCTOBOT TENTACLE PACKAGE"
]
```
Moreover, an [OctoBot tentacle package](https://github.com/Drakkar-Software/OctoBot-Tentacles-Template) must respect some rules explained on this link.

### Install a specific tentacle
*This tentacle have to be available in one of your tentacles repositories (see above).*

To install a tentacle: 
```
python start.py -p install NAME_OF_YOUR_TENTACLE
```

