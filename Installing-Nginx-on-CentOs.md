# Getting Started
Type the following if you are running a firewall:

`sudo firewall-cmd --permanent --zone=public --add-service=http` 

`sudo firewall-cmd --permanent --zone=public --add-service=https`

`sudo firewall-cmd --reload`

## Installing
Run the following commands:

1.Add the EPEL repository

`sudo yum install epel-release`

2. Install Nginx

`sudo yum install nginx`

3. Start Nginx

`sudo systemctl start nginx`

`sudo systemctl enable nginx`
## Testing

Go to `http://server_domain_name_or_IP/` in your browser

## File System 
### Default Server Root
`/usr/share/nginx/html`

### Server Block Configuration
`/etc/nginx/conf.d`

### Nginx Global Configuration
`/etc/nginx/nginx.conf`

# [Hyper Link to Ghost install guide](https://github.com/bigbulse/Linux/wiki/Installing-Ghost-on-CentOs) 

[Citation/Refrence ](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-centos-7)

