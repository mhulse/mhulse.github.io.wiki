## Work in progress May 1, 2017

First, [Install Vagrant](https://www.vagrantup.com) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads).

Use the links above to install manually, **or**:

```bash
$ brew cask install virtualbox vagrant vagrant-manager
```

Somewhere on you machine, create a directory for you Vagrant projects. I put mine here:

```bash
/Users/mhulse/dev/vagrant/<name of project>
```

**Note:** We’re going to organize our Vagrant boxes on a per-project basis.

Navigate to your new Vagrant project folder and run (**see caveats section below.**):

```bash
$ vagrant init debian/contrib-jessie64
```

I’m using the contrib version as it [supports syncing of files out-of-the-box](https://github.com/mitchellh/vagrant/issues/7157#issuecomment-198804896).

**Note:** The best place to find more boxes is [HashiCorp’s Atlas box catalog](https://atlas.hashicorp.com/boxes/search).

Edit your `Vagrantfile` and add this right under the port forwarding section:

```rb
  # Port forwarding for your web server:
  config.vm.network :forwarded_port, host: 80, guest: 80
  # … and mysql (if you use a local db):
  config.vm.network :forwarded_port, host: 3306, guest: 3306
```

Next, run:

```bash
$ vagrant up
```

**Common commands:**

```bash
$ vagrant ssh
$ vagrant halt
$ vagrant up
```

If you make changes to your `Vagrantfile`:

```bash
# Same as calling `halt` and `up`:
$ vagrant reload [vm-name] [--no-provision]
# Square brackets are optionals.
```

**For a full list of Vagrant’s CLI commands, see: [Command-Line Interface](https://www.vagrantup.com/docs/cli/)**

From here, you can ssh into the current running Vagrant box:

```bash
$ vagrant ssh
```

You are now connected to the Vagrant box at `/home/vagrant`.

Use this to disconnect:

```bash
$ logout
```

… and then this when you are done developing:

```bash
# Terminate the use of any resources by the virtual machine:
$ vagrant destroy
```

**Note:** The vagrant destroy command does not actually remove the downloaded box file. To completely remove the box file, you can use the `vagrant box remove` command.

## Automated provisioning, an example

Vagrant allows us to install dependencies, a.k.a. “[Automatic Provisioning](https://www.vagrantup.com/intro/getting-started/provisioning.html)” when running `vagrant up`; this will create your machine and Vagrant will automatically provision it.

First, here’s what your `Vagrantfile` should look like:

```rb
Vagrant.configure("2") do |config|

  config.vm.box = "debian/contrib-jessie64"

  # Port forwarding for your web server:
  config.vm.network :forwarded_port, host: 80, guest: 80
  # … and mysql (if you use a local db):
  config.vm.network :forwarded_port, host: 3306, guest: 3306

  # Run this shell script when setting up the machine:
  config.vm.provision :shell, path: "bootstrap.sh"

end
```

Create a file called `bootstrap.sh` next to your `Vagrantfile` and add these contents:

```shell
#!/usr/bin/env bash

DOCUMENT_ROOT="public_html/"
SERVER_NAME="dev.local"


#-----------------------------------------------------------------------

Message() {

  echo "---------------------------------------------"
  echo $1
  echo "---------------------------------------------"

}

Update() {

  Message "UPDATING PACKAGES"

  sudo apt-get update
  sudo apt-get upgrade

}

#-----------------------------------------------------------------------

Message "STARTING BOOTSTRAP!"

Update

Message "INSTALLING TOOLS AND HELPERS"

sudo apt-get install -y --force-yes software-properties-common

Message "INSTALLING PERSONAL PACKAGE ARCHIVES (PPAs)"

sudo add-apt-repository ppa:ondrej/php

Update

Message "INSTALLING PACKAGES"

sudo apt-get install -y --force-yes \
  apache2 \
  libapache2-mod-php7.1 \
  php7.1 \
  php7.1-bcmath \
  php7.1-cli \
  php7.1-common \
  php7.1-curl \
  php7.1-dev \
  php7.1-fpm \
  php7.1-gd \
  php7.1-json \
  php7.1-mbstring \
  php7.1-mcrypt \
  php7.1-memcached \
  php7.1-mysql \
  php7.1-opcache \
  php7.1-xml \
  php7.1-zip

Update

Message "CONFIGURING APACHE AND PHP"

sed -i "s/error_reporting = .*/error_reporting = E_ALL/" /etc/php/7.1/apache2/php.ini
sed -i "s/display_errors = .*/display_errors = On/" /etc/php/7.1/apache2/php.ini

sudo a2enmod rewrite

Message "CREATING VIRTUAL HOST"

sudo ln -fs /vagrant/app /var/www/app

cat << EOF | sudo tee -a /etc/apache2/sites-available/default.conf
ServerName localhost
<Directory "/var/www/">
    AllowOverride All
</Directory>
<VirtualHost *:80>
  DocumentRoot "/var/www/app/${DOCUMENT_ROOT}"
  ServerName "${SERVER_NAME}"
  ServerAlias "www.${SERVER_NAME}"
  ErrorLog "${APACHE_LOG_DIR}/${SERVER_NAME}-error.log"
  CustomLog "${APACHE_LOG_DIR}/${SERVER_NAME}-access.log" combined
  <Directory "/var/www/app/${DOCUMENT_ROOT}">
    IndexOptions +FancyIndexing NameWidth=*
    Options -Indexes +Includes +FollowSymLinks +MultiViews
    AllowOverride All
    Order allow,deny
    Allow from all
    Require all granted
  </Directory>
</VirtualHost>
EOF

sudo a2ensite default.conf

Message "RESTARTING APACHE"

sudo /etc/init.d/apache2 restart

Message "INSTALLING COMPOSER"

curl -s https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
sudo chmod +x /usr/local/bin/composer

Message "BOOTSTRAP FINISHED!"
```

From there:

```bash
# Start it:
$ vagrant up
# Reload, no provision:
$ vagrant reload
# Reload and provision:
$ vagrant reload --provision
```