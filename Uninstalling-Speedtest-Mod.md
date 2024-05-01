The Mod and only the Mod will be removed. The database will be preserved if it's not empty, but its backup will be deleted; be careful when uninstalling and clearing history.

# Via the Shell

You can use the button in settings or run this command in the shell.

    curl -sSL https://github.com/arevindh/pihole-speedtest/raw/master/mod | sudo bash -s -- -n

# With Docker

First use the button in settings, or the shell if you so choose, then revert to using the `pihole/pihole:latest` image if you haven’t been.