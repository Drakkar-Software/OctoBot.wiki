# Install and use OctoBot with python only (Unix distribution)
## Requirements
* Python3.7.X, Python3.7.X-dev, Python3.7.X-pip, git packages installed

## Installation
**First, make sure you have python3.7 and python3.7-dev and python3.7-pip installed on your computer.**

Clone the OctoBot repository
```bash
$ git clone https://github.com/Drakkar-Software/OctoBot
```

Install python packages :
```bash
$ cd OctoBot
$ cp ./config/default_config.json ./config.json
$ python3 -m pip install -r pre_requirements.txt
$ python3 -m pip install -r requirements.txt
$ python3 start.py -p install all
```

## Usage
The following command replaces _OctoBot Launcher_:
```
$ python3 start.py
```

## Python3
There **python3** is refering to your **Python3.7.X** installation, just adapt the commands to match your setup if any different (might be python, python3, python3.7, etc: it depends on your environment).