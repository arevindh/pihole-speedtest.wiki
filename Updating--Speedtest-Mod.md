# Here is how to update speedtestMod for pihole
    sudo su
**Get latest admin repo**

    cd /var/www/html/
    mv admin old_admin
    git clone https://github.com/arevindh/AdminLTE admin

**Update pihole using default command**
   
    pihole -up  
    
**Get latest webpage.sh file**

    cd /opt/pihole/
    mv webpage.sh webpage.sh.mod
    wget https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/webpage.sh
    chmod +x webpage.sh

Update version info

    pihole updatechecker local

If you encounter any problems please let me know.