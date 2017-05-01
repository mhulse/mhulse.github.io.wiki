## Work in progress May 1, 2017

First, [Install Vagrant](https://www.vagrantup.com) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads).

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
apt-get update
apt-get install -y apache2
if ! [ -L /var/www ]; then
  rm -rf /var/www
  ln -fs /vagrant /var/www
fi
$ apt-get install php-gd
$ apt-get install ext-dom
$ apt-get install php-xml
$ apt-get install php5-dom
$ apt-get install php7-dom
$ apt-get install php-dom
$ apt-get install php7.0-xml
$ apt-get install php7.0-xml
$ apt-get install php-dom
$ apt-get install php-xml
$ apt-get install memcached
$ apt-get install php-memcached
$ apt-get install software-properties-common
$ apt-get install software-properties-common
$ apt-get install -y php-memcached
$ apt-get install memcached
$ add-apt-repository ppa:ondrej/phpsudo apt-get install -y php-
$ apt-get install php7.0-memcached
```

$ vagrant up
$ run vagrant reload --provision
