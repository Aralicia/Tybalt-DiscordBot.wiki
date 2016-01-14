# Installation on Linux
For Linux, the procedure is mostly the same as Windows. Install [these requirements first]  
(https://github.com/Twentysix26/Red-DiscordBot/wiki/Requirements).
You need some more if you're installing it on Linux though. Freedom doesn't come without a cost. Namely, ffmpeg and opus.

##Compiling ffmpeg with openssl support

This is very important. You must specify openssl support when you compile it.  
You can follow [this article](http://ask.xmodulo.com/compile-ffmpeg-ubuntu-debian.html) (Ubuntu) or [this article](http://www.jeffreythompson.org/blog/2014/11/13/installing-ffmpeg-for-raspberry-pi/) (Raspberry Pi) but when you have to configure remember to add the `--enable-openssl` parameter. Like this:
###Ubuntu:  
`./configure --enable-nonfree --enable-gpl --enable-libx264 --enable-x11grab --enable-zlib --enable-openssl`  

###Raspberry Pi:  
`sudo ./configure --arch=armel --target-os=linux --enable-gpl --enable-libx264 --enable-nonfree --enable-openssl`

##Opus

On some distributions Opus is already installed, so you should check first. Installing it on Ubuntu is simple:

`sudo apt-get install libopus0`

And now, assuming everything went smooth, you're done. You can keep following the [Windows guides](https://github.com/Twentysix26/Red-DiscordBot/wiki#windows) to install Red herself, as the procedure is pretty much the same. The worst part is over.

***
####Having issues?
Some Linux users reported this issue: two different python versions installed together, with the older one being the default. It would probably be wiser to wipe completely the old one and install the requirements again, however some have resolved by copying the requirements from the old one directly to the newer:  
`/usr/local/lib/python3.4/dist-packages` -> `/usr/local/lib/python3.5/dist-packages`  
Probably not the most delicate way to deal with it but hey, it works.