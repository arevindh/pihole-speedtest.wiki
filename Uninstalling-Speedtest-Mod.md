## Uninstalling speedtest mod

Get original admin codebase from git

	sudo su
	cd /var/www/html
	mv admin mod_admin
	git clone https://github.com/pi-hole/AdminLTE admin

Get original webpage.sh file from git

	cd /opt/pihole/
	mv webpage.sh webpage.sh.mod
	wget https://github.com/arevindh/pi-hole/raw/master/advanced/Scripts/webpage.sh
	chmod +x webpage.sh

In case you need update pihole using 

	pihole -up