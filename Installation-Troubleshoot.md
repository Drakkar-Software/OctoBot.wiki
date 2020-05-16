# Troubleshoot
## Windows
### Time synchronization
This issue happens when an error message such as ```'recvWindow' must be less than ...``` appears.  
Open an administrator terminal and type:
```
net stop w32time
net start w32time
w32tm /resync
w32tm /query /status
```
Code from [serverfault.com](https://serverfault.com/questions/294787/how-do-i-force-sync-the-time-on-windows-workstation-or-server)

Another solution found by @alpi on discord channel : [timesynctool.com](http://www.timesynctool.com)
### OctoBot freeze
When running OctoBot on Windows, clicking into the OctoBot terminal (Powershell or Cmd) can freeze the log output and therefore freeze OctoBot execution (OctoBot will be waiting for the log to be published to continue).

To fix this issue, untick the "QuickEdit Mode" in your terminal properties and restart it.

![Powershell](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/powerShellEditMode.jpg)
![Cmd](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/cmdQuickEdit.jpg)

To open the properties menu, right click on the terminal window header and select "properties".
### Installation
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
## Linux
### Time synchronization
This issue happens when an error message such as ```'recvWindow' must be less than ...``` appears.  
On Debian or Ubuntu, open a terminal and type:
```bash
sudo service ntp stop
sudo ntpd -gq
sudo service ntp start
```
Requires `ntp` package installation `sudo apt-get install ntp`.

Code from [askubuntu.com](https://askubuntu.com/questions/254826/how-to-force-a-clock-update-using-ntp#256004).
### Installation
During pip install if you have SSL problems, open a terminal and type
```bash
pip3 install service_identity --force --upgrade
```
