# In your machine, locate your PostgreSQL bin, such as 'psql'
# Now connect to your target db server like:
``` powershell
admin@host:C:\PostgreSQL\pgsql\bin$ ./psql -U postgres postgres                                            
Password for user postgres:            
psql (10.13, server 9.6.9)
WARNING: Console code page (437) differs from Windows code page (1252)
         8-bit characters might not work correctly. See psql reference
         page "Notes for Windows users" for details.
Type "help" for help.
```

# Now connect to your target db (mostly the global or specific tenant)
```powershell
postgres=# \dn
  List of schemas
  Name  |  Owner
--------+----------
 public | postgres

postgres=#\l (this will list all db)

postgres=#\d myDB (this will show db schema)

postgres=# \c myDB (this will conn to db)
psql (10.13, server 9.6.9)
You are now connected to database "myDB" as user "postgres".
```
# Now you can list table schema (\d tablename), view table contents or modify it

myDB=# select state from machines where state = 'Disabled';
  state
----------
 Disabled
(1 row)
 
=# update machines set state = 'Alive' where state = 'Disabled';
UPDATE 1
=# select state from machines where state = 'Disabled';
 state
-------
(0 rows)
=#\q
```