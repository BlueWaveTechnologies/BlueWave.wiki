## Medical Product Purchasing Data
Premier Inc. is a commercial company that, among other things, collects data on what US hospitals and medical facilities are purchasing on a weekly basis. This data is proprietary and only available to Premier customers. 

## Downloading Data
Premier purchasing data is published once a week and is posted on a secure FTP (SFTP) site for download. The data itself is broken up into shards. The following command is used to download the latest shards to a local directory:

```console
java -jar bluewave-1.0.0.jar -download Premier -path /downloads/premier -username bluewave -password password
```

## Loading Data
To load the shards into the graph, simply run the following command:

```console
java -jar bluewave-1.0.0.jar -import Premier -path /downloads/premier
```

The import process will automatically select the latest shards and "upsert" records to avoid duplicate nodes. The import process will create the following node types:
* premier (transaction information)
* premier_facility (facility info associated with the transaction)
* premier_facility_location (census region and division)
* premier_product (product name)
* premier_product_manufacturer
* premier_product_manufacturer_parent
* premier_product_vendor
* premier_product_vendor_parent