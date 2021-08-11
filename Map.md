## Creating Visualizations Using Maps

The following are examples of visualizations created using maps and the associated cypher queries we used to create them. There will be screenshots to show you what it should look like.

### State Level Query

The following cypher query will give you state level data for each state about the number of beds available in that state, among other things. The number of beds is what we care about for this example.

``` 
MATCH (n:hospital_capacity)
WHERE
    n.collection_week='2021/02/19' and
    EXISTS (n.inpatient_beds_used_7_day_sum) and EXISTS (n.total_beds_7_day_sum)
RETURN
    n.collection_week as collection_week,
    n.state as state,
    sum(toFloat(n.total_beds_7_day_sum)) as beds,
    count(n.collection_week+n.state) as group_by
order by beds desc;
```

And here's what it should look like as a visualization.

![state level data visualization](https://i.imgur.com/t9Q5FCl.png)

Notice the dropdown on the left, it helps indicate the correct choices necessary to create this visualization

### County Level Query

The following cypher will be for a county level query which will show you data taken from counties across the United States. It deals with Covid-19 cases in each state across a time frame.

```
MATCH (n:covid_cases)
WHERE
       (n.ID STARTS WITH 'US' AND SIZE(n.ID)>4)
       AND n.Source='JHU'
       AND n.Date IN ['2021-07-11']
       AND n.Type IN ['Deaths']
RETURN
    substring(n.ID, 2) as county,
    n.Date as date,
    n.Cases as total,
    n.Cases_New as new,
    n.Type as type;
```

And here's a visualization using that data.

![county level data visualization](https://i.imgur.com/Eu9Phnx.png)
Note because of the data our color scale is showing that most counties in the US are relatively uniform, but there is some extreme outliers, the darker colors in this case.