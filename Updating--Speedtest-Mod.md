### Here is how to update speedtestMod for pihole
# Install Speedtest CLI  ++++ !!!!!!!!! Important !!!!!!!!!

sudo su

```
wget https://install.speedtest.net/app/cli/ookla-speedtest-1.0.0-armhf-linux.tgz (replace with your version)

tar -xvzf ookla-speedtest-1.0.0-armhf-linux.tgz

mv speedtest /usr/bin/speedtest

speedtest --version

```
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
