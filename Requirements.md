# Installing Red's requirements  
###Software
- [Install Python](https://www.python.org/downloads/). Red **needs** 3.5.0 32bit or superior. Remember to check ["Add python to path"](http://i.imgur.com/SJ6ND4w.jpg).  

- [Install Git](https://git-scm.com/download/win), don't forget to check ["Use Git from the Windows Command Prompt"](http://i.imgur.com/guis7EE.png)  

###Python libraries

**Windows:** open the start menu, type cmd, right click and open the command prompt as admin.  
**Linux:** open the console (Ctrl + Alt + T on Ubuntu)

With Red being modular, there's only one requirement that's necessary to run her. Any other requirement is dependent on the modules (cogs) you want to load. This is the full list, if you're not interested in certain modules feel free to ignore their requirements too.

**Red's requirement (_must_ install this):**
```
pip3 install git+https://github.com/Rapptz/discord.py@async
```
**cogs.audio requirements:**
```
pip3 install youtube_dl
pip3 install beautifulsoup4
```
[ffmpeg](https://www.ffmpeg.org/download.html) ([ffmpeg.exe](https://github.com/Twentysix26/Red-DiscordBot/raw/master/ffmpeg.exe), [ffplay.exe](https://github.com/Twentysix26/Red-DiscordBot/raw/master/ffplay.exe), [ffprobe.exe](https://github.com/Twentysix26/Red-DiscordBot/raw/master/ffprobe.exe)) and [libopus](https://www.opus-codec.org/downloads/) ([libopus-0.dll](https://github.com/Twentysix26/Red-DiscordBot/raw/master/libopus-0.dll)) must be installed too. Either install them from their original source or download the linked files and put them in Red's main folder (when you  install it, as explained in [the next guide](https://github.com/Twentysix26/Red-DiscordBot/wiki/Installing-with-git)).  
Of course .exe and .dll are only for Windows. [Linux users may refer to this](https://github.com/Twentysix26/Red-DiscordBot/wiki/Installing-on-Linux).

**cogs.image requirements:**
```
pip3 install imgurpython
```

Hopefully things went smoothly.  

If you're on Windows, it's time to install Red herself.
[Proceed here](https://github.com/Twentysix26/Red-DiscordBot/wiki/Installing-with-git).  

On Linux, your requirements are not yet fully installed. Proceed with [this guide](https://github.com/Twentysix26/Red-DiscordBot/wiki/Installing-on-Linux).