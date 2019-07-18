## Ruby language

The [`Vagrantfile`](../../blob/master/Vagrantfile) syntax is in the [Ruby Programming Language](https://www.ruby-lang.org/en/).

Some helpful tips to get you started in editing and debugging a `Vagrantfile`:

- Use double quoted strings when you need to do: `"Hello #{var}"`
- Use `puts ...` to print debug messages to the console.

## Multiple VMs in one Vagrantfile

Example `Vagrantfile`:

```ruby
Vagrant.configure("2") do |config|

    config.vm.define "debbie" do |debbie|
        debbie.vm.box = "debian/jessie64"
        debbie.vm.network :forwarded_port, host: 80, guest: 80
        debbie.vm.network :forwarded_port, host: 81, guest: 8080
        debbie.vm.network :forwarded_port, host: 3306, guest: 3306
        debbie.vm.network :forwarded_port, host: 2299, guest: 22
        debbie.vm.provision "shell", inline: "echo Hello"
    end
    
    config.vm.define "cindy" do |cindy|
        cindy.vm.box = "bento/centos-7.2"
        cindy.vm.network :forwarded_port, host: 8888, guest: 88
        cindy.vm.network :forwarded_port, host: 8080, guest: 80
        cindy.vm.network :forwarded_port, host: 3333, guest: 3306
        cindy.vm.network :forwarded_port, host: 2298, guest: 22
        cindy.vm.provision "shell", inline: "echo Hello"
    end
    
    config.vm.define "chelsea" do |chelsea|
        # ...
    end
    
    config.vm.define "cathy" do |cathy|
        # ...
    end
    
end
```

Next, via command line:

```bash
$ vagrant up # All machines boot up. Then …
$ vagrant ssh cindy
# … or:
$ vagrant ssh debbie
# … etc.
```

## Mounting VM as disk

### Windows OS

**Note:** This is an example of how my coworker does this … If you used this approach for this Vagrant setup, you would need to modify the `Vagrantfile`.

Example `Vagrantfile`:

```ruby
Vagrant.configure("2") do |config|

    config.vm.define "debbie" do |debbie|
        debbie.vm.box = "debian/jessie64"
        debbie.vm.network :forwarded_port, host: 80, guest: 80
        debbie.vm.network :forwarded_port, host: 81, guest: 8080
        debbie.vm.network :forwarded_port, host: 3306, guest: 3306
        debbie.vm.network :forwarded_port, host: 2299, guest: 22
        debbie.vm.provision "shell", inline: "echo Hello"
    end
    
    config.vm.define "cindy" do |cindy|
        cindy.vm.box = "bento/centos-7.2"
        cindy.vm.network :forwarded_port, host: 8888, guest: 88
        cindy.vm.network :forwarded_port, host: 8080, guest: 80
        cindy.vm.network :forwarded_port, host: 3333, guest: 3306
        cindy.vm.network :forwarded_port, host: 2298, guest: 22
        cindy.vm.provision "shell", inline: "echo Hello"
    end
    
    config.vm.define "chelsea" do |chelsea|
        # ...
    end
    
    config.vm.define "cathy" do |cathy|
        # ...
    end
    
end
```

Download and install [SFTP Net Drive](https://www.nsoftware.com/netdrive/sftp/).

Create a `debbie-ap.bat` file on your desktop:

```bat
@echo off
Start "" "C:\Program Files (x86)\SFTP Net Drive 2017\Sftpnetdrive.exe" start /profile:"debbie"
Start "" "C:\Program Files (x86)\SFTP Net Drive 2017\Sftpnetdrive.exe" start /profile:"cindy"
Start "" "C:\Program Files (x86)\SFTP Net Drive 2017\Sftpnetdrive.exe" start /profile:"chelsea"
Start "" "C:\Program Files (x86)\SFTP Net Drive 2017\Sftpnetdrive.exe" start /profile:"cathy"
```

![](https://user-images.githubusercontent.com/218624/40318022-1950eb40-5cd8-11e8-9a61-5a6daf2d63ce.png)

![](https://user-images.githubusercontent.com/218624/40318023-196b09a8-5cd8-11e8-91ac-420b3ba5002b.png)

### Mac OS

Download and install FUSE and SSHFS from [FUSE for macOS](https://osxfuse.github.io/).

... [More information coming soon](https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh) ...

Alternatively, you can use [Transmit](https://panic.com/transmit/):

![](https://user-images.githubusercontent.com/218624/40293151-631d5654-5c84-11e8-9ab0-d3b4940d4c39.png)

… once you have the server connection saved, select it, and choose <kbd>Servers</kbd> > <kbd>Mount as Disk...</kbd>

## Connect to VM MySQL using SSH tunnel and MySQL Workbench

The following tip [found here](https://www.barrykooij.com/connect-mysql-vagrant-machine/#comment-86263).

In [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) (or any MySQL tool) select connection method (Standard TCP/IP over SSH).

Port is usually `2222` for vagrant SSH:

- **Hostname:** `127.0.0.1:2222`
- **Username:** `vagrant`
- **SSH key file:** `/path/to/local/site/.vagrant/machines/default/virtualbox/private_key`

Then enter your DB settings:

- **Hostname:** `127.0.0.1`
- **Port:** `3306`
- **Username:** `root`

### Links

- [How To Use SSHFS to Mount Remote File Systems Over SSH](https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh)