## Introduction
Tired of the boring banners and advertisements you continuously see while you're browsing the net?
This set of scripts allows you to configure a Bind9 DNS Server so to filter out all that ads, plus tracking and malware activities, and keep blacklists and whitelists updated.

## I have already heard that somewhere...
The most widely used ads sinkhole is probabily [pi-hole](https://pi-hole.net). I tried hard with this guy, but, since I tailored my DNS and DHCP configuration on my needs, It's been very hard (read: impossible) to make Pi-Hole work together with my network conguration. The main problem was that, to haveall Pi-Hole features enabled, he has to be the main DNS and DHCP server of your network.
Since I had already customized all my configuration (Dynamic DNS, DHCP, guest network addressing, custom zones, etc.), I didn't want to reconfigure everything from scratch, so I decided to try to setup a DNS sinkhole by my own.