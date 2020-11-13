```
yum -y update
yum install -y git wget sqlite-devel screen
yum -y groupinstall "Development Tools"
yum -y install openssl-devel bzip2-devel libffi-devel
cd /root
wget https://www.python.org/ftp/python/3.8.3/Python-3.8.3.tgz
tar xvf Python-3.8.3.tgz
d Python-3.8*/
./configure --enable-loadable-sqlite-extensions && make && sudo make install
cd /srv/
git clone https://github.com/Drakkar-Software/OctoBot.git
cd OctoBot/
git checkout remotes/origin/0.4.0
yum install -y screen
python3.8 -m pip install virtualenv
virtualenv venv
source venv/bin/activate
pip install -r requirements.txt
python start.py tentacles --install --all
python start.py
```