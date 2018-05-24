# Installation
## Requirements
* Python 3.x ([download](https://www.python.org/downloads/))
* Git ([Download](https://git-scm.com/downloads))

## Instructions
### Windows
```batch
git clone https://github.com/Trading-Bot/CryptoBot
cd CryptoBot
python -m pip install -r requirements.txt
python start.py -p install all
```
### Linux
```bash
git clone https://github.com/Trading-Bot/CryptoBot
cd CryptoBot
pip3 install -r requirements.txt
python3 start.py -p install all
```
#### Raspberry
Use the following shell to install libs requirements
```bash
bash ./docs/install/raspberry-pre-install.sh
```
### From Docker
To pull the last beta version docker image : 
```
docker pull r.cfcr.io/herklos_marketplace/tradingbot/cryptobot:beta
```

To pull the last commit docker image : 
```
docker pull r.cfcr.io/herklos_marketplace/tradingbot/cryptobot:dev
```

## Troubleshoot
### Windows
* During *pip install -r requirements.txt* --> **Failed to install Twisted** : <br>
1. Download Twisted compiled for your platform [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/)<br>
2. `python -m pip install Twisted-17.XXXXXX.whl `<br>
3. `python -m pip install -r requirements.txt`<br>
* During *pip install -r requirements.txt* --> **Failed to install TA-lib** : <br>
1. Download TA-lib compiled for your platform [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/)<br>
2. `python -m pip install TA-lib-0.4.XXXXXX.whl `<br>
3. `python -m pip install -r requirements.txt`<br>
* To install Zipline : <br>
1. Download Zipline compiled for your platform [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/)<br>
2. `python -m pip install TA-lib-0.4.XXXXXX.whl `<br>
### Linux
* During *pip install -r requirements.txt* --> **Failed to install TA-lib** : <br>
```bash
bash ./docs/install/install-ta-lib.sh
```
* During pip install if you have some SSL problems try : 
```bash
pip3 install service_identity --force --upgrade
```