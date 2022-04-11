## Running on Windows without Installer

1. Download and unzip Neo4J Community Edition
2. Open Command Prompt and `cd` into the "bin" directory
3. Type `neo4j console` to start the server

If this is the first time you are running the server, you'll need to change the password


## Change Default Password 
1. Open Command Prompt and `cd` into the "bin" directory of your Neo4J server
2. Type `cypher-shell`
```console
cypher-shell
neo4j/neo4j  //default password
neo4j/abc123  //new password
:exit
```

## Java Home
If Neo4J fails to start with a message about the incorrect version of Java, you may need to set the correct path to Java. In the `neo4j.bat` simply set java_home by inserting this line:
```console
SET "JAVA_HOME=C:\Program Files\Java\jdk-11.0.4"
```