(Re)install the latest release of the Speedtest Mod, and/or the following options.

# Usage

    sudo bash /path/to/mod.sh [options]

or

    curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash [-s -- options]


# Options
  
* `-u, --update, up`        also update Pi-hole, unless Systemd is not being used (ie. not in Docker)
* `-b, --backup`            preserve stock Pi-hole files for faster offline restore
* `-o, --online`            force online restore of stock Pi-hole files even if a backup exists
* `-i, --install`           skip restore of stock Pi-hole*
* `-r, --reinstall`         keep current version of the mod, if installed*
* `-t, --testing`           install the latest commit
* `-n, --uninstall, un`     remove the mod and its files, but keep the database
* `-d, --database, db`      flush/restore the database if it's not/empty (and exit if this is the only arg given)
* `-v, --version`           display the version of the mod
* `-x, --verbose`           show the commands being run
* `-c, --careless`          skip checking for missing dependencies
* `-h, --help`              display this help message

*for when not updating Pi-hole nor switching repos

# Examples
  
    sudo bash /opt/pihole/speedtestmod/mod.sh -ubo
    sudo bash /opt/pihole/speedtestmod/mod.sh -i -r -d
    sudo bash /opt/pihole/speedtestmod/mod.sh --uninstall
    curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash -s -- -u