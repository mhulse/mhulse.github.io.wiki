### Database backup and testing

1. Login to WebFaction’s Control Panel and go to the [Databases section](https://my.webfaction.com/databases).
1. Click on the [phpPgAdmin link](https://webxxxx.webfaction.com/phpPgAdmin/).
1. Login to phpPgAdmin.
1. Click on the `public` schema and click on “Export” (far right).
1. Use these settngs:

 ![settings](https://cloud.githubusercontent.com/assets/218624/5991040/81ec4fa8-a987-11e4-8323-7ef61ca794b9.png)

1. Click “Export”.
1. On your local machine, start [`psql`](http://postgresapp.com/) and open [pgAdmin3](http://www.pgadmin.org/download/macosx.php).
1. In pgAdmin3, double-click on database to connect, then click on the `public` schema.
1. Click on Plugins > PSQL Console.
1. From the command line, run:

 ```sql
\i /path/to/yourfile.sql
```

 **Tip:** From the command line, you can type `\i ` and then drag/drop the `.sql` file into the the terminal window and hit return key.

### ALTERing existing table

To **enlarge an existing column**:

```sql
ALTER TABLE epd_incident ALTER COLUMN ofc TYPE varchar(200);
```
 ... where the `ofc` column had been a `varchar(35)`, now it's 200.

Also:

```sql
ALTER TABLE epd_incident ALTER COLUMN priority DROP NOT NULL;
```

Also:

```sql
ALTER TABLE epd_incident ALTER COLUMN pd_id TYPE bigint;
```

To **add columns to an existing table** (this avoids having to do the `dumpdata`, make change(s), `loaddata` routine):

```sql
BEGIN;
ALTER TABLE turin_image 
    ADD "cms_picture_id" int,
    ADD "priority_id" int,
    ADD "fileheader_id" int;
COMMIT;
```

The above creates what adding

```python
    cms_picture_id = models.IntegerField(null=True, blank=True)
    priority_id = models.IntegerField(null=True, blank=True)
    fileheader_id = models.IntegerField(null=True, blank=True)
```

to the `model.py` would do (and you have to add the above to the `model.py` to keep the ORM happy).

**Two examples of adding a column to an existing table:**

```sql
BEGIN;
ALTER TABLE turin_story
    ADD "freelance" boolean not null default false;
COMMIT;
```
This one is a URLField named `image_url` with default length of 200:

```sql
BEGIN;
ALTER TABLE lights_location ADD "image_url" varchar(200) not null default '';
COMMIT;
```

If your **ALTER** hangs, your table could be locked. To see what's locking it (where `ballot_contest` is the table in question):

```sql
SELECT * 
    FROM pg_locks 
    WHERE relation = (
                        SELECT oid 
                            FROM pg_class 
                            WHERE relname='ballot_contest'
);
```