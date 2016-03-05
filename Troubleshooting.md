# Common issues

Take a moment to read the error you're getting and see if the solution is already in this page.  I'm not reporting the full error here, only a line, so read carefully.

## Installation issues  

![](https://cdn.discordapp.com/attachments/133049553984159745/146030943642058752/unknown.png)  
Upgrade discord.py using:
```
pip3 install --upgrade git+https://github.com/Rapptz/discord.py@async
```
![](https://cdn.discordapp.com/attachments/133049553984159745/146034256890691584/unknown.png)  
You're missing some files. [Read and follow the instructions for cogs.audio](https://github.com/Twentysix26/Red-DiscordBot/wiki/Requirements#python-libraries). These files need to be in the main Red-DiscordBot folder:  
![](https://cdn.discordapp.com/attachments/133049553984159745/146068865208680458/unknown.png)  

`OSError: [WinError 193] %1 is not a valid Win32 application`

Your python is not 32bit like specified in the instructions. Install it. If you're extra sure that you did, you probably have two different installations of Python and the default is 64bit

`TypeError: type object got multiple values for keyword argument 'mute'`

Your discord.py is outdated. Update it. If you already did, do `pip uninstall discord.py` and do it again.


`The credentials you put in settings.json are wrong. Take a look.`

Exactly what you should do. Either delete settings.json and restart or edit it manually.

`AttributeError: 'Permissions' object has no attribute 'manage messages'`

Your discord.py is outdated. Update it. If you already did, do `pip uninstall discord.py` and do it again.

`ImportError: No module named 'discord'`

Your discord.py wasn't installed. Make sure you instal with a command prompt and admin rights.

`SyntaxError: invalid syntax`

Your python is inferior to 3.5.0. Red needs at least 3.5.0 32bit to run. Install it.  
If you already did you might have two different versions of python and the older one is the default.

## Configuration issues

> Red is not responding to my commands

Red needs a separate account. Create a new one, don't use yours.

##Other issues
`BlockingIOError: [WinError10035] A non-blocking socket operation could not be completed immediately`

It's most likely the connection on your end. Get a stable connection (not wifi) and restart the bot. It fixes this problem 99% of the time.

>Why is Red spamming streamalerts?

It could be the streamer at fault or the Twitch API freaking out.

>How do I submit my own cog?

Send your .py file to either Twentysix or JennJenn on discord server. Once approved, it will be posted in the #user_made_cogs channel.

>Can I submit my own trivia list?

Of course! Feel free to send it to us or the Trivia "issue" on our github.

***

**If you reached the end of this list and your problem is not here, [head into #support](https://discord.gg/0k4npTwMvTpv9wrh) to get some help.**