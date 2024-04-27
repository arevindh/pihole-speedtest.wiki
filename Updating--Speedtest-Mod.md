You can use the `(Re)install Latest` button in the web interface's speedtest settings in most cases, or one of the following methods, to update the Mod along with Pi-hole.

# Via the Shell

## No New Upstream Core or FTL Release

Simply use what I like to call CD mode:

    curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash -s -- -ci

## New Upstream Core or FTL Release

Run Pi-hole's update:

    curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash -s -- -u

# With Docker

## No New Upstream Core or FTL Release

You can use the button, the shell, or the following.

## New Upstream Core or FTL Release

If you're using a (modded) image, pull the updated version like described [here](https://github.com/pi-hole/docker-pi-hole/?tab=readme-ov-file#upgrading--reconfiguring) and [reinstall](https://github.com/arevindh/pihole-speedtest/wiki/Installing-Speedtest-Mod). If you're building the image, rebuild it without cache.