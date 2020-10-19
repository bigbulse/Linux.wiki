## Installation
Run the either command depending on your linux distro:

CentOs - `sudo yum install httpd`

Ubuntu - `sudo apt-get install httpd`

## Configuring the Firewall
Run the following commands to open ports:

`sudo firewall-cmd --permanent --add-port=80/tcp`

`sudo firewall-cmd --permanent --add-port=443/tcp`

Next, navigate to "/etc/httpd/conf/"
Then do:
`vi /httpd.conf`

Scroll down to where it says: `Listen 80` and add the following below that: `Listen 443`

Now run: 

`sudo systemctl enable http`

`sudo systemctl start http`


