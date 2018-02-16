# Here is how to update speedtestMod for pihole
    sudo su
**Get latest admin repo**

    cd /var/www/html/admin

    git remote -v 
	
    #if git remote -v  gives something  "origin  https://github.com/arevindh/AdminLTE"   

    git pull

    # if git remote -v  gives something  "mod  https://github.com/arevindh/AdminLTE"   

    git pull mod master
	
    ### If there is any problems with pulls try

    cd /var/www/html/
    mv admin 3.1_admin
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