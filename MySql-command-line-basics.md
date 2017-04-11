Dumb and load sql:

```bash
$ mysqldump -u root health_connect_alpha > micky_dump.sql
$ mysql -u root < file.sql
```

Enter into mysql prompt using (in this case, `root` is the user):

```bash
$ mysql -u root -p
# Probably no password if using root, so just hit return.
```

Useful commands (enter into `$ mysql` command prompt):

```mysql
# List databases:
> SHOW DATABASES;

# List mysql users:
> SELECT User FROM mysql.user;

# Create a user:
> CREATE USER 'user'@'localhost' IDENTIFIED BY 'password';

# Create a database:
> CREATE DATABASE dbname;

# User permission for specific database:
> GRANT SELECT, INSERT, DELETE ON dbname.* TO 'user'@'localhost';

# When finished with permission changes:
> FLUSH PRIVILEGES;

# View grants:
> SHOW GRANTS FOR 'user'@'localhost';

# Import SQL:
> USE dbname;
> SET autocommit=0; source dbname.sql; COMMIT;
```