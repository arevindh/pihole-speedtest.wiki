You can use the `(Re)install Latest` button in the web interface's speedtest settings in most cases, or one of the following methods, to update the Mod along with Pi-hole.

# Via the Shell

Run the script again to find the last versions of the Mod compatible with your version of Pi-hole.

    curl -sSL https://github.com/arevindh/pihole-speedtest/raw/master/mod | sudo bash

Or use the update option to update Pi-hole, too.

    curl -sSL https://github.com/arevindh/pihole-speedtest/raw/master/mod | sudo bash -s -- -u

# With Docker

If there's a new Pi-hole release, or if you want to, pull the updated image and rebuild without cache. See [installing](https://github.com/arevindh/pihole-speedtest?tab=readme-ov-file#with-docker) for the Compose commands. The official instructions contain [equivalent commands](https://github.com/pi-hole/docker-pi-hole/?tab=readme-ov-file#upgrading--reconfiguring) for Run, after which you'll need to [reinstall](https://github.com/arevindh/pihole-speedtest?tab=readme-ov-file#via-the-shell) the Mod if you’re not using the modded image. 