# Time synchronization problems
## Windows
Open an administrator terminal
```
net stop w32time
net start w32time
w32tm /resync
w32tm /query /status
```
Code from [serverfault.com](https://serverfault.com/questions/294787/how-do-i-force-sync-the-time-on-windows-workstation-or-server)

Another solution found by @alpi on discord channel : [timesynctool.com](http://www.timesynctool.com)

## Linux
- Debian / Ubuntu :
```
sudo service ntp stop
sudo ntpd -gq
sudo service ntp start
```
Requires `ntp` package installation `sudo apt-get install ntp`.

Code from [askubuntu.com](https://askubuntu.com/questions/254826/how-to-force-a-clock-update-using-ntp#256004).