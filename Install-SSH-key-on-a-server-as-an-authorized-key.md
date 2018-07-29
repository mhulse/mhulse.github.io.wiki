This makes it so you don’t have to type in your password when connecting to server via SSH:

```bash
$ ssh-copy-id user@11.1.11.111
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
user@11.1.11.111's password:

Number of key(s) added:        1

Now try logging into the machine, with:   "ssh 'user@11.1.11.111'"
and check to make sure that only the key(s) you wanted were added.
```

