# Installation on Linux

A general guide, tested on Ubuntu 15.10 and Raspberry Pi (WIP), made by NepNep.  

Or you might want to try these easy install scripts, [for Ubuntu and Debian Distros](https://github.com/Twentysix26/Red-DiscordBot/wiki/Ubuntu-Debian-Install-script) and [for Raspeberry Pi (Don't Use, WIP) ](https://github.com/Twentysix26/Red-DiscordBot/wiki/Raspberry-Pi-Install-script).  

###Add the FFMPEG repository first, then install that

```
cd
sudo add-apt-repository ppa:mc3man/trusty-media
sudo apt-get install ffmpeg
sudo apt-get update
sudo apt-get install libssl-dev openssl
sudo apt-get install git make nasm pkg-config libx264-dev libxext-dev libxfixes-dev zlib1g-dev
sudo apt-get install libxext-dev
```

###Installing Python 3.5.1  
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

###Installing Git
`sudo apt-get install git`  


###Requirements 
```
sudo pip3.5 install git+https://github.com/Rapptz/discord.py@async
sudo pip3.5 install requests
sudo pip3.5 install youtube_dl
sudo pip3.5 install beautifulsoup4
```  


###Installing Libopus0  
`sudo apt-get install libopus0`  

###Red  
```
cd
cd Desktop/
sudo git clone https://github.com/Twentysix26/Red-DiscordBot.git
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