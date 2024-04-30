# Options
  
## Installation
* `-u, --update,    up            `  also update Pi-hole
* `-r, --reinstall                `  keep current version of the mod, if installed
* `-t, --testing                  `  install the beta version of the mod

## Restoration

* `-n, --uninstall, un            `  purge the mod, keeping the speedtest package, logs, and database
* `-b, --backup                   `  backup Pi-hole for faster offline restore
* `-o, --online                   `  force online restore of Pi-hole

## Standalone

* `-d, --database,  db            `  flush/restore the database if it's not/empty
* `-s, --speedtest[=<sivel|libre>]`  install Ookla's or the specified CLI even if another is already installed
* `-x, --verbose                  `  show the commands being run
* `-v, --version                  `  display the version of the mod and exit
* `-h, --help                     `  display this help message and exit