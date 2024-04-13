You can use the `(Re)install Latest` button in the web interface's speedtest settings, or one of the following methods, to update the Mod along with Pi-hole. To see available options, please look at the [wiki](https://github.com/arevindh/pihole-speedtest/wiki/The-Mod-Script).

> **Docker Note**
> You will need to rebuild the image without cache if there's a new official Pi-hole release that you want to get.

# Via the Shell

The same as the install command, but also runs Pi-hole's update if not in Docker.

    curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash -s -- -u

# Docker Compose

You can use the button or the shell! You can also rebuild the image without cache, for example:

    docker compose down; docker compose build --no-cache; docker compose up -d