## Ubuntu Install

```console
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://debian.neo4j.com/neotechnology.gpg.key | sudo apt-key add -
sudo add-apt-repository "deb https://debian.neo4j.com stable 4.1"
sudo apt install neo4j
```

## Enable, Start, and Stop Service

```console
sudo systemctl enable neo4j.service
sudo systemctl start neo4j.service
sudo systemctl status neo4j.service
sudo systemctl stop neo4j.service
```

## Change Default Password 
```console
cypher-shell
neo4j/neo4j  //default password
neo4j/abc123  //new password
:exit
```

## Change Default Port

```console
sudo vi /etc/neo4j/neo4j.conf
dbms.default_listen_address=0.0.0.0
dbms.connector.bolt.listen_address=:8182
```

## Upgrade Neo4J

```console
wget -O - https://debian.neo4j.com/neotechnology.gpg.key | sudo apt-key add -
echo 'deb https://debian.neo4j.com stable latest' | sudo tee -a /etc/apt/sources.list.d/neo4j.list
sudo apt-get update
sudo apt-get upgrade
```