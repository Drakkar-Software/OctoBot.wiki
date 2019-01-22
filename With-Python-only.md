# Install and use OctoBot with python only (Unix distribution)
## Requirements
* Python 3.7.X

## Installation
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
The following command replaces 'OctoBot Launcher' :
```
$ python3 start.py
```
