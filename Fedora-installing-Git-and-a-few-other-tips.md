Some might say this is a best practice: Ensure the existing packages are up to date before installing anything new:


```bash
dnf update
```

You could turn on the `-y` flag (meaning “say yes to any questions”) but you may end up nuke a/many config file(s) in the update process. In other words, let it prompt you throughout the update process and you can decide what to do as it updates.

> Example of a config getting nuked would be the Firewalld; `dnf update` may close all the ports (default setting) if you had modified the config file before the update.

Once the update completes, it’s likely you’ll need to reboot (basically, if anything system-level updates, you‘ll need to reboot). Logging-out and back in (of your session) may work under some circumstances too.

To reboot:

```bash
reboot
```

To restart apache:

```
systemctl restart httpd
```

Where `httpd` is the name of the service. The above is called the “standard system d interface”; it’s likely to work all the time for many different services (in comparison, `apachectl restart` works too, but it could change or be removed in future, so it’s best to use the `systemctl` command instead).