# Update OctoBot with python only when using OctoBot code directly from dev branch

## Requirements
* **Python3.7.X**, **git** and an installed and **functional OctoBot setup** cloned from [OctoBot github repository](https://github.com/Drakkar-Software/OctoBot)

## Linux
```bash
$ git pull origin dev
$ sudo python3 -m pip install -U Octobot-Tentacles-Manager
$ python3 start.py -p update all
```
There **python3** is refering to your **Python3.7.X** installation, just adapt the commands to match your setup if any different (might be python, python3, python3.7, etc: it depends on your environment).

## Windows
```bash
git pull origin dev
python -m pip install -U Octobot-Tentacles-Manager
python start.py -p update all
```
There **python** is refering to your **Python3.7.X** installation, just adapt the commands to match your setup if any different (might be python, python3, python3.7, etc: it depends on your environment).