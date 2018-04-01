# Installation
## Requirements
* Python 3.x ([download](https://www.python.org/downloads/))
* Git ([Download](https://git-scm.com/downloads))

## Instructions
### LINUX
```
git clone https://github.com/Herklos-Bots/CryptoBot
cd CryptoBot
sudo pip install git+https://github.com/Herklos-Bots/BotCore
sudo pip install -r requirements.txt
```
### Windows
```
git clone https://github.com/Herklos-Bots/CryptoBot
cd CryptoBot
python -m pip install git+https://github.com/Herklos-Bots/BotCore
python -m pip install -r requirements.txt
```

## Troubleshoot
### Windows
* During *pip install -r requirements.txt* --> **Failed to install Twisted** 
--> Solution : * Download Twisted compiled for your platform [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/)
               * `python -m pip install Twisted-17.XXXXXX.whl `
               * `python -m pip install -r requirements.txt`