## Creating Visualizations Using Maps

The following are examples of visualizations created using maps and the associated cypher queries we used to create them. There will be screenshots to show you what it should look like.

### State Level Query
The following cypher query will give you state level data for each state about the number of beds available in that state, among other things. The number of beds is what we care about for this example. 
```MATCH (n:hospital_capacity)
WHERE
    n.collection_week='2021/02/19' and
    EXISTS (n.inpatient_beds_used_7_day_sum) and EXISTS (n.total_beds_7_day_sum)
RETURN
    n.collection_week as collection_week,
    n.state as state,
    sum(toFloat(n.total_beds_7_day_sum)) as beds,
    count(n.collection_week+n.state) as group_by
order by beds desc;```
And here's what it should look like as a visualization.
![state level data visualization](https://i.imgur.com/pQP2J6B.png)
