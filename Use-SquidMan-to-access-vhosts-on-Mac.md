Use [SquidMan](http://squidman.net/squidman/) to allow your mobile device to preview your `vhost`s over the LAN.

**Important:** Do **NOT** use `.local` as your spoof `tld` as iOS(8) does not like this (for reasons unknown). I choose to use `.proxy` to make spoofed domains easy to remember (e.g., <http://git.proxy>).

### Spoof

I use [Hosts](http://www.macupdate.com/app/mac/40003/hosts) for the spoof.

Spoof example:

![screen shot 2014-12-20 at 3 16 37 pm](https://cloud.githubusercontent.com/assets/218624/5516576/763cdf58-885b-11e4-96b9-c584326ce33a.png)

**Note:** Don't forget to click the lock icon or close the window, otherwise the spoof may not take effect.

### Apache `vhost`

Example `vhost`:

```apache
<VirtualHost *:80>
	DocumentRoot "/Users/mhulse/github"
	ServerName git.proxy
	ServerAlias www.git.proxy
	ErrorLog "logs/git.proxy-error.log"
	CustomLog "logs/git.proxy-access.log" combined
	#DirectoryIndex index.html
	<Directory "/Users/mhulse/github">
		IndexOptions +FancyIndexing NameWidth=*
		Options +Includes +FollowSymLinks +Indexes
		AllowOverride All
		Order allow,deny
		Allow from all
		Require all granted
	</Directory>
</VirtualHost>
```

Using the above, enable apache on your local machine.

### iOS device IP

Get IP address of your device by going to `Settings` → `Wi-Fi` and click on the current network’s info icon:

![ip-address](https://cloud.githubusercontent.com/assets/218624/5516618/ae16135c-885d-11e4-8a3c-30a4daab63e0.png)

Next, look under the “IP ADDRESS” section to find your phone’s IP address:

![network-info](https://cloud.githubusercontent.com/assets/218624/5516619/ae1699c6-885d-11e4-84e1-e5822c33f6aa.png)

### SquidMan proxy

Download [SquidMan](http://squidman.net/squidman/).

Install it. Allow it to install what it needs to get going.

Open preferences; mirror these settings:

![general](https://cloud.githubusercontent.com/assets/218624/5516624/4a08a8c4-885e-11e4-9e0d-45a239def56c.png)

Input your device’s IP on the ”Clients” page:

![clients](https://cloud.githubusercontent.com/assets/218624/5516627/a300026a-885e-11e4-801d-1915eea7dab7.png)

On the “Template” page, add a `#` (comment) at the beginning of the `http_access deny to_localhost` line. For example:

```apache
# protect web apps running on the proxy host from external users
#http_access deny to_localhost
```

Immediately following, add this code:

```apache
# hosts file
hosts_file /private/etc/hosts
```

Save and “Start Squid” (can’t hurt to restart Apache).

### Enable proxy

On your iOS device, back in the current network settings, do this:

![proxy](https://cloud.githubusercontent.com/assets/218624/5516641/a0919f6a-885f-11e4-8d8a-62a52f126cb1.png)

### Test

You should now be able to connect to your local machine’s `vhost`s using your mobile device using spoofed domain from above (i.e., <http://git.proxy>); **note that the `http://` is required** when trying to connect from you i-device.

### Further reading

* [Testing a Mac OS X web site using a local hostname on a mobile device](http://egalo.com/2012/05/29/testing-mac-web-site-using-local-hostname-on-mobile-device/)