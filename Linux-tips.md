Add Linux user:

```bash
# List local users:
$ cut -d: -f1 /etc/passwd
# Add a new user:
$ sudo adduser myuser
# Remove a user:
$ sudo userdel myuser && rm -r /home/myuser
# Set password:
$ sudo passwd myuser
Changing password for user myuser.
New password: xxxx
Retype new password: xxxx
```

Groups:

```bash
# Create new group:
$ sudo groupadd mynewgroup
$ groups <username>
# No username will default to your user:
$ groups
# Add user to existing group:
$ sudo usermod -a -G <existing-group> <user>
```