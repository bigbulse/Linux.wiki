# Downloading/Installing Ghost
You must have [mysql](https://computingforgeeks.com/how-to-install-mysql-8-0-on-rhel-8/) installed first 

Install nodejs:

`sudo yum install dnf`

`curl -sL https://rpm.nodesource.com/setup_10.x | bash -`

`sudo yum clean all && sudo yum makecache fast`

`sudo yum install -y gcc-c++ make`

`sudo yum install -y nodejs`

Run `node -v` and make sure the version is above 10.

Run the following commands:

`sudo yum install npm`

`sudo useradd ghostadmin`

`sudo passwd ghostadmin`

`sudo usermod -aG wheel ghostadmin`

`sudo npm i -g ghost-cli`

And then test:

`which ghost`

### Create Ghost directory
`sudo mkdir -p /var/www/ghost`

`sudo chown ghostadmin:ghostadmin /var/www/ghost`

`sudo chmod 775 /var/www/ghost`

`sudo su - ghostadmin`

`cd /var/www/ghost`

`mkdir blog.example.com`

`cd blog.example.com`

### Install Ghost

`ghost install local`


## Configuration
Create the config 

`sudo cp config.example.js config.js`

Open the file:

`sudo vi config.js`

Make changes to the file so that it looks similar to this:

...

config = {

    // ### Production

    // When running Ghost in the wild, use the production environment

    // Configure your URL and mail settings here

    production: {

        url: 'http://your_domain_or_ip_address',

        mail: {},

...


### Start Ghost:
`sudo npm start --production`

Output should be similar to this:

ghost@0.11.7 start /var/www/ghost

node index

WARNING: Ghost is attempting to use a direct method to send email.

It is recommended that you explicitly configure an email service.

Help and documentation can be found at http://support.ghost.org/mail.

Migrations: Creating tables...
...

Ghost is running in production...

Your blog is now available on http://your_domain_or_ip_address

Ctrl+C to shut down

## Configuring Nginx to Proxy Requests to Ghost

Shutdown the Ghost terminal with `Ctrl+C`

Navigate to the ngix directory:

`cd /etc/nginx/`

Create the following directories:

`sudo mkdir sites-available`

`sudo mkdir sites-enabled`

Create the following file in the `sites-available` directory:

`sudo vi /etc/nginx/sites-available/ghost`

Again, use this to make the file:

server {

    listen 80;

    server_name your_domain_or_ip_address;

    location / {

    proxy_set_header HOST $host;

    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_set_header X-Real-IP $remote_addr;

    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_pass         http://127.0.0.1:2368;

    }

}

Save and exit. Create a syslink in `sites-enabled`:

`sudo ln -s /etc/nginx/sites-available/ghost /etc/nginx/sites-enabled/ghost`

In order for Ngnix to use this file we have to modify the Nginx configuration file. 
Open the Ngnix configuration file:

`sudo vi nginx.conf`

Underneath wehere it says `include /etc/nginx/conf.d/*.conf;` add the following:

` include /etc/nginx/sites-enabled/*;`

Then comment out the ENTIRE server block, which is underneath the line we added

Save the file then run this command:

`sudo nginx -t`

Output should look like this if correct:

`nginx: the configuration file /etc/nginx/nginx.conf syntax is ok`

`nginx: configuration file /etc/nginx/nginx.conf test is successful`

Then restart the service:

`sudo systemctl restart nginx`

### For further work refer to the following link:
[Citation/Refrence](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ghost-on-centos-7)

