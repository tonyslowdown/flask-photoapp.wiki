## Setting up a linux machine for web dev

Option 1: Virtual Machine
* Download Ubuntu 14.04.02 .iso file from http://www.ubuntu.com/download (Desktop or Server)
* Set up virtual machine on Parallels or VirtualBox

Option 2: Hosted Server
* Sign up for a free AWS EC2 instance (for 1 year) and set up an instance and select Ubuntu 14.04.02 for the OS

## Install some dependencies and tools
* Access virtual machine using ssh or open terminal within Ubuntu (if you installed the desktop version)
* From the terminal, enter the following commands to update packages and install some dependencies

```bash
sudo apt-get update
sudo apt-get -y upgrade
sudo apt-get install -y git emacs libapache2-mod-wsgi libmysqlclient-dev libfreetype6-dev libpng-dev libxft-dev libcurl4-openssl-dev python-gi apache2 graphviz cssmin Xvfb
sudo apt-get install -y python-pip python-dev build-essential libpq-dev postgresql postgresql-contrib
sudo pip install --upgrade pip virtualenv ipython
sudo pip install --upgrade --allow-external Pyrex     --allow-unverified Pyrex    Pyrex
sudo pip install --upgrade --allow-external pygobject --allow-unverified pygobjec pygobject
```

## Fork git repo into your own github account
Please read https://help.github.com/articles/using-pull-requests/

## Clone git repo and install more dependencies
```bash
cd ~
git clone git@github.com:<your github username>/flask-photoapp.git
cd flask-photoapp
sudo pip install -r requirements/dev.txt
```

## Add remote upstream repository in order to pull updates from the original repository to your fork 
Please read https://help.github.com/articles/syncing-a-fork/

## Deploy development version of the application
```bash
python manage.py deploy
```

### Run development server
```bash
python manage.py runserver -h 0.0.0.0 -p 5000
```
The web application can be viewed in a browser at the following url: http://127.0.0.1:5000
* If you're running Ubuntu Desktop within a virtual machine, open Firefox within the virtual machine and go to the url above.
* If you're running Ubuntu Server within a virtual machine, set up port forwarding ([Parallels](http://download.parallels.com/desktop/v4/docs/en/Parallels_Desktop_Users_Guide/22245.htm) or [VirtualBox](http://www.howtogeek.com/122641/how-to-forward-ports-to-a-virtual-machine-and-use-it-as-a-server/)), then open a browser within your host machine and go to the url above.
* If you're using AWS, open a browser and go to http://\<Server IP Address\>:5000

### Create an admin user for the application
Open an ipython interpreter with the Flask web application context
```bash
python manage.py shell
```
In the ipython shell, create an admin user with the following command
```python
User.create_admin('\<username\>@\<domain.com\>', '\<username\>', '\<password\>')
```
You can now log into the flask application using this account.
