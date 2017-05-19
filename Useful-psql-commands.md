Switch to user:

```bash
$ sudo -i -u databasename
```

… fire up the psql prompt:

```bash
$ psql
```

You can connect to a specific database like so:

```bash
$ psql -d postgres
```

PostgresSQL version:

```psql
# SELECT version();
```

You can view your databases using:

```psql
# \l
```

Show all functions:

```psql
# \df databasename.*
```

Show details of a function:

```psql
# \sf+ functionName
```

Connect to databse:

```psql
# \c awarehealth
```

List all tables for an existing database you are already connected to:

```psql
# \dt
```

List schema tables:

```psql
# \dt+
```

list all schemas with:

```psql
# \dn
```

Show all columns for a given table including type information, references and key constraints:

```psql
# \d [table_name]
```

List users:

```psql
# \dt
```

If you’re all done, you can exit using:

```psql
# \q
```