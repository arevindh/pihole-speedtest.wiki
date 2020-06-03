### Here is how to update speedtestMod for pihole

# Install Speedtest CLI (Important)

[Install Speedtest CLI](https://www.speedtest.net/apps/cli)

# One-click Update

`curl -sSL https://github.com/arevindh/pihole-speedtest/raw/master/update.sh | bash`

# Manual instructions


`sudo apt update`

`sudo apt install jq -y`

## Revert to pi-hole official pihole
### Revert admin 
    sudo su
    cd /var/www/html/
    rm -rf admin
    git clone https://github.com/pi-hole/AdminLTE admin
### Revert pi-hole 
    cd /opt/pihole/
    rm webpage.sh
    wget https://github.com/pi-hole/pi-hole/raw/master/advanced/Scripts/webpage.sh
    chmod +x webpage.sh
## Update Pihole

    pihole -up  

## Get latest speedtest admin repo  
    cd /var/www/html/
    mv admin org_admin # remove old org_admin folder if exists
    git clone https://github.com/arevindh/AdminLTE admin
    
## Get latest webpage.sh file
    cd /opt/pihole/
    mv webpage.sh webpage.sh.org # remove old webpage.sh.org file if exists
    wget https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/webpage.sh
    chmod +x webpage.sh

## Update version info
    pihole updatechecker local

Dark Version avaiable [Here](https://github.com/arevindh/pihole-speedtest/wiki/Dark-version-Pi-hole-Mod-speedtest)

If you encounter any problems please [let me know](https://plus.google.com/u/1/communities/108951097876035380103).