#Ubuntu/Debian Autoinstaller

Save this as a .sh file and run it. Made by NepNep.

```
#!/bin/sh
cd
sudo add-apt-repository -y ppa:mc3man/trusty-media
sudo apt-get install ffmpeg -y
sudo apt-get update
sudo apt-get install libssl-dev openssl -y
sudo apt-get install git make nasm pkg-config libx264-dev libxext-dev libxfixes-dev zlib1g-dev -y
sudo apt-get install libxext-dev -y
sudo mkdir pythonbuild
cd pythonbuild/
sudo wget https://www.python.org/ftp/python/3.5.1/Python-3.5.1.tgz
sudo tar xvfz Python-3.5.1.tgz
cd Python-3.5.1/
sudo ./configure
sudo make -j2
sudo make install
cd
sudo apt-get install git -y
sudo pip3.5 install git+https://github.com/Rapptz/discord.py@async
sudo pip3.5 install requests
sudo pip3.5 install youtube_dl
sudo pip3.5 install beautifulsoup4
cd
cd Desktop/
sudo git clone https://github.com/Twentysix26/Red-DiscordBot.git
cd Red-DiscordBot
sudo python3 red.py
```

Dont know how to run it? No Problem
```
sudo chmod +x PATH/TO/SCRIPT.sh
PATH/TO/SCRIPT.sh
```