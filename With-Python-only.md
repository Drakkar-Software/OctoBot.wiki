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
$ pip3 install -r pre_requirements.txt
$ pip3 install -r requirements.txt
$ python3 start.py -p install all
```

## Usage
The following command replaces _OctoBot Launcher_:
```
$ python3 start.py
```
