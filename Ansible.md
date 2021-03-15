Start by creating an account named "deployer" on all machines you wish to install ansible on. It should be the same password and it should have sudo.

### CentOs install
`sudo apt install ansible sshpass python3-paramiko`

Next add the following file to /etc/sudoers.d/sys265

![file](https://raw.githubusercontent.com/bigbulse/Linux/master/sudoers.PNG)

This file allows for you to elevate without need of a password

Next, create a [RSA keypair](https://github.com/bigbulse/Linux/wiki/Creating-an-RSA-key-pair)

Now you should be able to passwordlessly ssh between each ansible machine via deployer. 

## Setting up Ansible
Start by making the roles directory:

`mkdir -p ansible/roles`

Now create an inventory file in the ansible directory. Fill it with the machines runnuing ansible

`echo ansible1 >> inventory.txt`

Test the inventory file with a ping:

`ansible all -m ping -i inventory.txt`

## Using Ansible
Now you're ready to start deploying scripts across your ansible network. You can find those here, https://galaxy.ansible.com/

This is a pretty straightforward task. First you download a module with ansible-galaxy. Then create the yml file. Then finish it by tagging hosts in inventory.txt and running the script with ansible-playbook.

I will show you an example. Here is how you would download docker.

`cd /home/user/ansible`

`ansible-galaxy install suzuki-shunsuke.docker_ce_centos`

`sudo nano roles/docker.yml`

![](https://raw.githubusercontent.com/bigbulse/Linux/master/Capture.PNG)

`sudo nano inventory.txt`

[docker]

ansible1

`ansible-playbook -i inventory.txt roles/docker.yml`
