Following are the steps to dumping and restoring a Neo4j database. 

1. Stop the database that is currently running
2. Navigate to the location of the database
3. Enter the /bin folder and open up a powershell
4. Run the following command to dump the contents of your database:
.\neo4j-admin.bat dump --database=<dbname> --to=<dumpdestination><br>


The dbname should be the name of your database.<br>
You can obtain a list of databases and their names within your DBMS by running the command "show databases" in your Neo4j browser.<br>
The dumpdestination should be a path to a directory that you want the dump file to be stored in. You must create the directory prior to pointing to it.<br>

5. To restore, you may either restore the dump file to an existing database or create a new database and load the dump file.
6. Run the following command to load the dump onto a database:
.\neo4j-admin.bat load --from=<dumpfiledestination> --database=<dbname> --force<br>

The dumpfiledestination refers to the exact path of the dump file you created in step 4.<br>
The dbname is the name of the db into which you would like to load the data.


