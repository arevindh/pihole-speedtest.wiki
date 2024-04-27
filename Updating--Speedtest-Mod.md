You can use the `(Re)install Latest` button in the web interface's speedtest settings in most cases, or one of the following methods, to update the Mod along with Pi-hole.

# Via the Shell

Use the update option:

    curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash -s -- -u

# With Docker

If there's a new upstream release, or if you want to, pull the updated image and rebuild without cache. See [installing](https://github.com/arevindh/pihole-speedtest/wiki/Installing-Speedtest-Mod#with-docker) for the Compose commands. The official instructions contain [equivalent commands](https://github.com/pi-hole/docker-pi-hole/?tab=readme-ov-file#upgrading--reconfiguring) for Run, after which you'll need to [reinstall](https://github.com/arevindh/pihole-speedtest/wiki/Installing-Speedtest-Mod#via-the-shell) the Mod if you’re not using the modded image. 