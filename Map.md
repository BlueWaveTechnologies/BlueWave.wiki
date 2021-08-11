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

### Using Supply Chains

A newer feature allows you to use Supply Chains, which are another node in the explorer that you can use to create your data. While currently you have to enter the data into it manually, it can be used to create visualizations that are useful to you. We will not be going into the exact ways to create a Supply Chain, but I will be showing you a couple I've created, with fictionalized data. 

![mask supply chain](https://i.imgur.com/RfGzQDI.png)

This is a simple supply chain for the production of masks. Starting on the left we and going right we see that a Korean manufacturer exports its goods to China, who then exports their goods to both the US and Germany. They could then continue on, but for the purposes of this demonstration this is all it does.

![mask supply chain map](https://i.imgur.com/7S88HXy.png)

If you follow the drop downs on the left, which shows the new links map mode, you'll end up with this. Which shows connections between countries. Uniquely for countries exporting to the US, we actually map out the most likely ports of Export and Ports of Import. In the case of China-US, that would be Shanghai to the Port of LA. The thickness of the connection line is determined by the linkage quantity shown in the previous picture. The larger the quantity, the bigger the line.

![state level supply chain map](https://i.imgur.com/pnzKQEF.png)

We can also do the same with state level supply chains. Following the same principles as before. Currently we cannot mix the two as they different map modes. Nor is there a county level supply chain map, it will currently not work at all for you if you try that.