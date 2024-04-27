# Options
  
* `-b, --backup       `      preserve stock Pi-hole files for faster offline restore
* `-o, --online       `      force online restore of stock Pi-hole files even if a backup exists
* `-i, --install      `      skip restore of stock Pi-hole*
* `-c, --continuous   `      skip check for missing dependencies
* `-r, --reinstall    `      keep current version of the mod, if installed*
* `-t, --testing      `      install the latest commit
* `-u, --update,    up`      also update Pi-hole, unless Systemd is not being used (ie. not in Docker)
* `-n, --uninstall, un`      remove the mod and its files, but keep the database
* `-d, --database,  db`      flush/restore the database if it's not/empty (and exit if this is the only arg given)
* `-x, --verbose      `      show the commands being run
* `-v, --version      `      display the version of the mod and exit
* `-h, --help         `      display this help message and exit

*for when not updating Pi-hole nor switching repos