# US Hospital Data

## Hospital Locations from DHS

The US Department of Homeland Security (DHS) maintains a list of hospital locations in the Homeland Infrastructure Foundation-Level Data (HIFLD) that can be downloaded here:

https://hifld-geoplatform.opendata.arcgis.com/datasets/hospitals/


## Hospital Locations and Capacity from HHS

The US Department of Health and Human Services (HHS) is publishing a list of hospitals, including hospital capacity and COVID stats that can be downloaded here:

https://healthdata.gov/Hospital/COVID-19-Reported-Patient-Impact-and-Hospital-Capa/uqq2-txqb

### Loading Data:

```
java -jar bluewave-1.0.0.jar -import /share/data/HHS/COVID-19_Reported_Patient_Impact_and_Hospital_Capacity_by_Facility_--_RAW.csv -node hospital_capacity -keys 0,1
```

