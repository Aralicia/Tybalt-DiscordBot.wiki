# Installation on Linux

A general guide, tested on Ubuntu 15.10 and Raspberry Pi (WIP), made by NepNep.  

~~Or you might want to try these easy install scripts, [for Ubuntu and Debian Distros](https://github.com/Twentysix26/Red-DiscordBot/wiki/Ubuntu-Debian-Install-script).~~ [Need to update them]  

###Lets just get this general headache out of the way
```
sudo apt-get install software-properties-common python-software-properties git make nasm pkg-config libx264-dev libxext-dev libxfixes-dev zlib1g-dev libssl-dev openssl
```
###Add the FFMPEG repository first, then install that

```
cd
sudo add-apt-repository ppa:mc3man/trusty-media
sudo apt-get install ffmpeg
sudo apt-get update
```

###Installing Python 3.5.1  (adjust "-j2" to however many cores on your machine. ie -j4)
```
cd
sudo mkdir pythonbuild
cd pythonbuild/
sudo wget https://www.python.org/ftp/python/3.5.1/Python-3.5.1.tgz
sudo tar xvfz Python-3.5.1.tgz
cd Python-3.5.1/
sudo ./configure
sudo make -j2
sudo make install
```

###Requirements 
Not *all* of these are required, refer to [this](https://github.com/Twentysix26/Red-DiscordBot/wiki/Requirements) for further explanations.
```
sudo pip3.5 install git+https://github.com/Rapptz/discord.py@async
sudo pip3.5 install youtube_dl
sudo pip3.5 install beautifulsoup4
sudo pip3.5 install imgurpython
```   

###Red  
```
cd
cd Desktop/
sudo git clone -b develop --single-branch https://github.com/Twentysix26/Red-DiscordBot.git Red-DiscordBot
cd
```

###Running Red  
```
sudo python3 Desktop/Red-DiscordBot/red.py
```
or
```
cd Desktop/Red-DiscordBot/
sudo python3 red.py
```

###Updating Red
```
cd Desktop/Red-DiscordBot/
sudo git pull
```