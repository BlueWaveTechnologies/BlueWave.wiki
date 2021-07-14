## Medical Device Manufacturers
The US government requires all medical devices that are manufactured or sold in the US to register with the FDA. The FDA manages this information in the Registration & Listing database.  
- Source: https://open.fda.gov/data/downloads/

## Loading Data

```console
java -jar bluewave-1.0.0.jar -config ../config.json -import C:\registrationlisting.json -vertex registrationlisting -target /results
```
