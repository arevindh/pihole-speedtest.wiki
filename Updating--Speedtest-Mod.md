You can use the `(Re)install Latest` button in the web interface's speedtest settings in most cases, or one of the following methods, to update the Mod along with Pi-hole.

# Via the Shell

## No New Upstream Core or FTL Release

Simply use what I like to call CD mode:

    curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash -s -- -ci

## New Upstream Core or FTL Release

### Not Using Docker

Run Pi-hole's update:

    curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash -s -- -u

### Using Docker

[Get the updated image](https://github.com/pi-hole/docker-pi-hole/?tab=readme-ov-file#upgrading--reconfiguring) and [reinstall](https://github.com/arevindh/pihole-speedtest/wiki/Installing-Speedtest-Mod)

# Docker Compose

You can use the button or the shell! If there's a new Core or FTL release, or you just want to, rebuild the image without cache:

    docker compose down; docker compose build --no-cache; docker compose up -d