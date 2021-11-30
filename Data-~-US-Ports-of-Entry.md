## US Ports of Entry

The United States Customs and Border Protection Agency (CBP) inspects and examine passengers and cargo at 328 ports of entry.
CBP publishes a list of ports of entry here:

https://www.cbp.gov/contact/ports

You can find addresses of ports for a specific like this:

https://www.cbp.gov/contact/ports/ca

Bluewave can be used to scrape the CBP website, download and geocode addresses, and load the data into the database.

### Downloading Data:
```
java -jar bluewave-1.0.0.jar -download USPorts -path /data
```


### Loading Data:
```
java -jar bluewave-1.0.0.jar -import /data/us_ports_of_entry.csv -node us_ports_of_entry -keys 0
```