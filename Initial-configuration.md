## Files description
* `blacklist-zone.header`: contains the DNS zone definition for addresses we want to blacklist.
* `whitelist-zone.header`: contains the DNS zone definition for addresses we want to whitelist.
* `update-blacklist.sh`: bash script that updates the addresses in the DNS blacklist zone.
* `update-whitelist.sh`: bash script that updates the addresses in the DNS whitelist zone.
* `rpz-config.txt`: configuration parameters that should be added to the current BIND configuration in order to enable RPZ.
* `zones.txt`: blacklist and whitelist zone definitions.

## Files location
Once you downloaded the scripts, put all the files in your `/usr/local/bin` folder.

## BIND Customization
1. Edit `blacklist-zone.header` and `whitelist-zone.header` files, and replace the `<YOUR_LOCAL_DOMAIN>` part with the name of your local DNS domain.
2. Copy the contents of the `rpz-config.txt` in your `named.conf.local` file, replacing the `<YOUR_LOCAL_DOMAIN>` part with the name of your local DNS domain. So we added two more zones (whitelist and blacklist) to let BIND know what to blacklist and what to whitelist. 

If you look at the `response-policy` section, you can see that the policy applied to the whitelist zone is `passthru`, that informs BIND to not apply RPZ filtering to the addresses included in this zone.
We can do the same for the blacklist zone, but in this case we have two options:
1. Let BIND return an [NXDOMAIN](https://tools.ietf.org/html/rfc8020) answer (non-existing domain) to tell the client that the requested domain does not exist.
2. Fool the client, redirecting it to the endpoint we want. In this case clients always get an address resolution from the DNS, and a [200 OK](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) response from the server, making them believe that the request was successful.

I prefer the second way, so we need something to use as a "global redirect url" for all blacklisted content...

## Introducing Pixelserv
