Following are the steps to dumping and restoring a Neo4j database. 

## Backup

1. Stop the database that is currently running
2. Run the following command to dump the contents of your database:
```console
neo4j-admin dump --database=dbname --to=dumpdestination
```

The dbname should be the name of your database.

You can obtain a list of databases and their names within your DBMS by running the command "show databases" in your Neo4j browser.

The dumpdestination should be a path to a directory that you want the dump file to be stored in. You must create the directory prior to pointing to it.

## Restore

To restore, you may either restore the dump file to an existing database or create a new database and load the dump file.

Run the following command to load the dump onto a database:
```console
neo4j-admin load --from=dumpfiledestination --database=dbname --force
```
The dumpfiledestination refers to the exact path of the dump file you created in step 2.

The dbname is the name of the db into which you would like to load the data.


