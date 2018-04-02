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
* During *pip install -r requirements.txt* --> **Failed to install Twisted** : <br>
1. Download Twisted compiled for your platform [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/)<br>
2. `python -m pip install Twisted-17.XXXXXX.whl `<br>
3. `python -m pip install -r requirements.txt`<br>
* During *pip install -r requirements.txt* --> **Failed to install TA-lib** : <br>
1. Download Twisted compiled for your platform [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/)<br>
2. `python -m pip install TA-lib-0.4.XXXXXX.whl `<br>
3. `python -m pip install -r requirements.txt`<br>
### Linux
* During *pip install -r requirements.txt* --> **Failed to install TA-lib** : <br>
--> Download [ta-lib-0.4.0-src.tar.gz](http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-src.tar.gz) and:
```
untar and cd
./configure --prefix=/usr
make
sudo make install
python -m pip install -r requirements.txt
```