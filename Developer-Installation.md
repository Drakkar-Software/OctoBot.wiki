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
python3 -m pip install -r pre_requirements.txt
python3 -m pip install -r requirements.txt
python3 start.py -p install all
```
There **python3** is refering to your **Python3.7.X** installation, just adapt the commands to match your setup if any different (might be python, python3, python3.7, etc: it depends on your environment).
#### Raspberry
On Raspberry, you might need to use the following script to install Python3 libs requirements.
```bash
bash ./docs/install/raspberry-pre-install.sh
```
Then you can proceed to the [Linux installation](https://github.com/Drakkar-Software/OctoBot/wiki/Developer-Installation#linux).

Note that python3.7 might be available under the name **python3.7** after this installation.