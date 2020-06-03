# Tentacle Manager
OctBot is fully modular, so you can install any modules you want ! 

![tentacles](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/tentacles.jpg)

You can find in [this](https://github.com/Drakkar-Software/OctoBot-Tentacles) repository all default tentacles (modules) you can create to custom your own cryptocurrencies trader bot.

**It's very simple !**
If you used [OctoBot's launcher](https://github.com/Drakkar-Software/OctoBot/wiki/Installation#instructions) to install OctoBot, you dont need to do this.

Otherwise, after the [developper installation](https://github.com/Drakkar-Software/OctoBot/wiki/Installation#developer-installation) of your OctoBot, you just have to type : 
```
python start.py -p install all
```

And all the default tentacles package from this repository will be installed (and activated).

If you want to modify or disable some of them [see this wiki page](https://github.com/Drakkar-Software/OctoBot/wiki/Customize-your-OctoBot).

## Add new tentacles packages to your OctoBot

### Using the web interface

![tentacles_packages](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/tentacles_packages.jpg)

Got to the **Tentacles** section on the navigation bar, then go to **INSTALL TENTACLES PACKAGES** and register the address (local or url) of the wanted tentacles packages. This will automatically install the package in your OctoBot.

### Manually
If you want to use a personal package or repository just add in your *user/config.json* file : 
```
"tentacles-packages": [
    "URL OR LOCAL PATH TO AN OCTOBOT TENTACLE PACKAGE"
]
```
Moreover, an [OctoBot tentacle package](https://github.com/Drakkar-Software/OctoBot-Tentacles-Template) must respect some rules explained on this link.

## Install a specific tentacle
*This tentacle have to be available in one of your tentacles repositories (see above).*

To install a tentacle, type: 
```
python start.py -p install NAME_OF_YOUR_TENTACLE
```

