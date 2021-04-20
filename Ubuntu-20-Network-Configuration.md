### Setting up the network
Let's start by backing up the netplan config file:

`sudo cp /etc/netplan/00-installer-config.yaml /etc/netplan/00-installer-config.yaml.bak`

Now we can begin adding the static ip addresses:

`sudo vi /etc/netplan/00-installer-config.yaml`

By default the file should resemble this:

network:

  ethernets:

   enp0s3:

   dhcp4: true

  version: 2

You can modify it like this:

 ethernets:

  enp0s3:

 > dhcp4: no

 > addresses:

     - 10.0.5.12
 > gateway4: 10.0.5.2

 > nameservers:

      search: [blaise.local]

      addresses: [10.0.5.5]

 version: 2

### Execute the changes
`sudo netplan apply`

And verify:

`ip addr`