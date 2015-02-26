## Setting up the dev machine

Option 1: Virtual Machine
* Download Ubuntu 14.04.02 .iso file from http://www.ubuntu.com/download (desktop or server)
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

## Clone git repo and install more dependencies
```bash
cd ~
git clone https://github.com/jjinking/flask-photoapp.git
cd flask-photoapp
sudo pip install -r requirements/dev.txt
```

## Deploy development version of the application
```bash
python manage.py deploy
```