## Global COVID Data

- Source: https://github.com/CSSEGISandData/COVID-19_Unified-Dataset
- Fields: ID,Date,Cases,Cases_New,Type,Age,Sex,Source
- Unique Keys: 0,1,4,7

## Downloading Data
```console
git clone
```

## Updating Data
```console
cd /share/data/JHU/COVID-19_Unified-Dataset
sudo git pull
```

## Extract CSV
```console
sudo python3 rds_to_csv.py -f /share/data/JHU/COVID-19_Unified-Dataset/COVID-19.rds
```

## Load CSV
```console
sudo java -jar bluewave-1.0.0.jar -import /share/data/JHU/COVID-19_Unified-Dataset/COVID-19.csv -node covid_cases -keys 0,1,4,7
```