## Files description
* `blacklist-zone.header`: contains the DNS zone definition for addresses we want to blacklist.
* `whitelist-zone.header`: contains the DNS zone definition for addresses we want to whitelist.
* `update-blacklist.sh`: bash script that updates the addresses in the DNS blacklist zone.
* `update-whitelist.sh`: bash script that updates the addresses in the DNS whitelist zone.
* `rpz-config.txt`: configuration parameters that should be added to the current BIND configuration in order to enable RPZ.
* `zones.txt`: blacklist and whitelist zone definitions.

## Files location
Once you downloaded the scripts, put all the files in your `/usr/local/bin` folder.

## Customization
Edit `blacklist-zone.header` and `whitelist-zone.header` files, and replace the `<YOUR_LOCAL_DOMAIN>` part with the name of your local DNS domain.
Copy the contents of the `rpz-config.txt` in your `named.conf.local` file, replacing the `<YOUR_LOCAL_DOMAIN>` part with the name of your local DNS domain. So we add two more zones (whitelist and blacklist) to let BIND know what to blacklist and what to whitelist.

