# Getting started
Firstly, make sure your CentOs is update to date.
You can use the following commands to update.

`sudo yum install epel-release`

`sudo yum update -y && sudo reboot`

Now we have to install Pip and virtualenv to be able to use Django

### Install Pip
`sudo yum install python-devel python-setuptools python-pip`

`sudo pip install --upgrade pip`

### Install virtualenv
`cd ~`

`sudo pip install virtualenv`


## Installing django
Now that we have those tools set up, we can begin installing Django.

First, set up virtual environment

`virtualenv djangoenv`

Now activate the environment

`source ~/djangoenv/bin/activate`

(use `deactivate` to exit)

Now that you are in the ssh terminal, `pip install django`

### Allow port 8000
`sudo firewall-cmd --zone=public --permanent --add-port=8000/tcp`

`sudo firewall-cmd --reload`

## Testing
Create directory "prj1":
`cd ~`

`django-admin startproject prj1`

Run all these to get started:
`cd prj1/`

`python manage.py migrate`

`python manage.py createsuperuser`

After setting up the admin account, open "settings.py" in the prj1 directory>
Navigate to "ALLOW_HOSTS" 
And add `'ip_of_machine', 'localhost', '127.0.0.1`

`python manage.py runserver 0.0.0.0:8000`


### Access webserver
`http://<your-Vultr-server-IP>:8000`

`http://<your-Vultr-server-IP>:8000/admin`

[additonal information](https://docs.djangoproject.com/en/dev/intro/tutorial01/#intro-tutorial01)