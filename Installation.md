# Installation
## Instructions

![launcher](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/launcher.jpg)

- Open the OctoBot launcher [release page](https://github.com/Drakkar-Software/OctoBot-Launcher/releases)
- Download launcher_windows.exe for Windows or launcher_linux for Linux
- Start the launcher
- Click on "Update OctoBot"

## Troubleshoot
### Linux
- If you can't start the launcher, please type `chmod +x launcher_linux`

# Developer Installation
## Requirements
* Python 3.7 ([download](https://www.python.org/downloads/))
* Git ([Download](https://git-scm.com/downloads))

## Instructions
### Windows
**Python3.6 or Python3.7 have to be in environment variable** :

During [python install](https://www.python.org/downloads) check *add to environment var* checkbox.

Open a command line and type :
```batch
git clone https://github.com/Drakkar-Software/OctoBot
```
Then go to *OctoBot/docs/install/windows* and start **windows_installer.bat**

### Linux
```bash
git clone https://github.com/Drakkar-Software/OctoBot
```
You can use **linux_installer.sh** in *OctoBot/docs/install* or manually install :

```bash
cd OctoBot
cp ./config/default_config.json ./config.json
pip3 install -r pre_requirements.txt
pip3 install -r requirements.txt
python3 start.py -p install all
```
#### Raspberry
Use the following shell to install libs requirements
```bash
bash ./docs/install/raspberry-pre-install.sh
```
Note that python3.6 might be available under the name **python3.6** after this installation.

## Troubleshoot
### Windows
* During *pip install -r requirements.txt* --> **Failed to install Twisted** : <br>
1. Download Twisted compiled for your platform [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/)<br>
2. `python -m pip install Twisted-17.XXXXXX.whl `<br>
3. `python -m pip install -r requirements.txt`<br>
* During *pip install -r requirements.txt* --> **Failed to install lru_dict** : <br>
1. Download Lru_dict compiled for your platform [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/)<br>
2. `python -m pip install lru_dict‑1.1.6‑XXXXX.whl `<br>
3. `python -m pip install -r requirements.txt`<br>
* During *pip install -r requirements.txt* --> **Failed to install cytoolz** : <br>
1. Download cytoolz compiled for your platform [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/)<br>
2. `python -m pip install cytoolz‑0.9.0.1‑XXXXX.whl `<br>
3. `python -m pip install -r requirements.txt`<br>
* During *pip install -r requirements.txt* --> **Failed to install pycares** : <br>
1. Download pycares compiled for your platform [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/)<br>
2. `python -m pip install pycares‑2.3.0‑XXXXX.whl `<br>
3. `python -m pip install -r requirements.txt`<br>
### Linux
* During pip install if you have some SSL problems try : 
```bash
pip3 install service_identity --force --upgrade
```