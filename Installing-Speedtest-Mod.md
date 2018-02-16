Start with installing required packages on your Raspberry Pi / Linux


`sudo apt install python-pip`
`sudo pip install speedtest-cli`
`sudo apt install sqlite3`
`#Configure correct timezone for graph *Need for graph to work correctly`
`sudo dpkg-reconfigure tzdata  `
`#select your timezone`

Find php version 
`> php -v`
if it is 5.x

`sudo apt install php5-sqlite`

if it is 7.x

`sudo apt install php7.0-sqlite`

Restart Pi

sudo reboot

You can try run it using

speedtest-cli -h

If Everything is ok, proceed to next step