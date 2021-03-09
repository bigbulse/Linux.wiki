Run the following commands to add new users:

> sudo useradd name

> sudo passwd name

To give them permissions: 
>usermod -aG wheel name

To check what groups this user is in:
> groups
>>In CentOs, "wheel" is the admin group


### RSA login 
`sudo useradd -m -d /home/$1 -s /bin/bash $1`

`sudo mkdir /home/$1/.ssh`

`sudo cp path/to/key/id_rsa.pub /home/$1/.ssh/authorized_keys`

`sudo chmod 700 /home/$1/.ssh`

`sudo chmod 600 /home/$1/.ssh/authorized_keys`

`sudo chown -R $1:$1 /home/$1/.ssh` - This command gives the user ownership of their directory