## Requirements
* Python 3.7 ([download](https://www.python.org/downloads/))
* Git ([Download](https://git-scm.com/downloads))

## Instructions
### Windows
**Python3.7 has to be in environment variable** :

During [python install](https://www.python.org/downloads) check *add to environment var* checkbox.

Open a command line and type :
```batch
git clone https://github.com/Drakkar-Software/OctoBot
```
Then go to *OctoBot/docs/install* and start **windows_installer.bat**

### Linux
**First, make sure you have python3.7 and python3.7-dev and python3.7-pip installed on your computer.**

Clone OctoBot repository:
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
*Here python3 and pip3 refer to the 3.7 version of each, you might need to adapt the syntax on your computer.*
#### Raspberry
Use the following shell to install libs requirements
```bash
bash ./docs/install/raspberry-pre-install.sh
```
Note that python3.7 might be available under the name **python3.7** after this installation.