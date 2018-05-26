# Installation
## Requirements
* Python 3.6 ([download](https://www.python.org/downloads/))
* Git ([Download](https://git-scm.com/downloads))

## Instructions
### Windows
Open a command line and type :
```batch
git clone https://github.com/Trading-Bot/CryptoBot
```
Then go to *CryptoBot/docs/install/windows* and start **windows_installer.bat**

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
If this script is producing an error and you can't easilly install Python3.6, here is a step by step guide:
1. Install the required libraries, some might already be installed
```bash
sudo apt-get update
sudo apt-get install build-essential tk-dev libncurses5-dev libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev
```
2. Install Python3.6
```bash
wget https://www.python.org/ftp/python/3.6.5/Python-3.6.5.tar.xz
tar xf Python-3.6.5.tar.xz
cd Python-3.6.5
./configure
make
sudo make altinstall
```
3. Update service_identity
```bash
pip3.6 install service_identity --force --upgrade
```
Note that python will be available under the name **python3.6** after this installation
### From Docker
To pull the last beta version docker image : 
```
docker pull r.cfcr.io/herklos_marketplace/tradingbot/cryptobot:alpha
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
### Linux
* During *pip install -r requirements.txt* --> **Failed to install TA-lib** : <br>
```bash
bash ./docs/install/install-ta-lib.sh
```
* During pip install if you have some SSL problems try : 
```bash
pip3 install service_identity --force --upgrade
```