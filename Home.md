# The Mod Script

The script was written because the Mod needed an installation manager -- manually cloning and swapping repos was tedious and took a hot minute. No more! This process has been automated with performance, efficiency, and a little flexibility in mind. You can choose whether to back up files or skip dependency checks, to reinstall/repair the Mod or update it, and more! While its main features are available in the web interface, most of the options aren't. The default action is to sync local Pi-hole repositories with our latest release.

## Usage

    sudo bash /path/to/mod.sh [options]

or

    curl -sSLN //link/to/mod.sh | sudo bash [-s -- options]

## Examples

Please look at these for more information.

[Installing](https://github.com/arevindh/pihole-speedtest/wiki/Installing-Speedtest-Mod) | [Updating](https://github.com/arevindh/pihole-speedtest/wiki/Updating--Speedtest-Mod) | [Uninstalling](https://github.com/arevindh/pihole-speedtest/wiki/Uninstalling-Speedtest-Mod)