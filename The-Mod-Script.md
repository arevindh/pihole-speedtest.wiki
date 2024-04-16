(Re)install the latest release of the Speedtest Mod, and/or the following options.

# Usage

    sudo bash /path/to/mod.sh [options]

or

    curl -sSLN //link/to/mod.sh | sudo bash [-s -- options]

# Examples
  
    sudo bash /opt/pihole/speedtestmod/mod.sh -ubo
    sudo bash /opt/pihole/speedtestmod/mod.sh -i -r -d
    sudo bash /opt/pihole/speedtestmod/mod.sh --uninstall
    curl -sSLN https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/speedtestmod/mod.sh | sudo bash -s -- -u