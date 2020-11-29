# Downloading/Installing Ghost
Run the following commands:

`wget https://ghost.org/zip/ghost-latest.zip`

`sudo yum update -y`

`sudo yum install unzip -y`

And to unzip:

`sudo mkdir /var/www`

`sudo unzip -d /var/www/ghost ghost-latest.zip`

Change to the Ghost directory:

`cd /var/www/ghost/`

Install Ghost dependence:

`cd /var/www/ghost/`

## Configuration
Copy example config located at `/var/www/ghost/config.js`:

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


[Citation/Refrence](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ghost-on-centos-7)

