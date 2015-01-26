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