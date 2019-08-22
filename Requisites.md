Obviously, you need a working [Bind9](https://www.isc.org/bind/) installation. RPZ support for Bind9 starts from version 9.8, so ensure you have an updated version of your DNS Server software.  
My setup runs on a [Raspberry Pi](https://www.raspberrypi.org) Version 1.0b (512 Mb RAM) with [Raspbian](http://raspbian.org) Stretch
## Other packages required
- awk (`sudo apt-get install gawk`)
- curl (`sudo apt-get install curl`)
- sed (`sudo apt-get install sed`)
- sort, tail, tee, uniq (`sudo apt-get install coreutils`)
## Optional packages
- [Pixelserv](http://proxytunnel.sourceforge.net/pixelserv.php), super minimal webserver that only serves a 1x1 pixel transparent gif file.
