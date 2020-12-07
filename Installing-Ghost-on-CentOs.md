# Downloading/Installing Ghost
You must have [mysql](https://computingforgeeks.com/how-to-install-mysql-8-0-on-rhel-8/) installed first 
[Link 2](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-centos-7)
[Link 3](https://dev.mysql.com/downloads/repo/yum/)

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


