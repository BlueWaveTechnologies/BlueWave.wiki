## Creating Visualization using scatter chart
The following is an example of a visualization created using scatter charts and the associated cypher queries used to create it.
The screenshots will show you the type of visualization expected.

First, we will create the input data. This can be done by dragging the input data button onto the canvas.

![](https://i.imgur.com/q2DjuTa.png)

The cypher query we will use is the following:
``` 
MATCH (n:covid_cases)
WHERE
       (n.ID STARTS WITH 'US' AND SIZE(n.ID)>4)
       AND n.Source='JHU'
       AND n.Date IN ['2021-02-13','2021-02-14','2021-02-15','2021-02-16','2021-02-17','2021-02-18','2021-02-19']
       AND n.Type IN ['Confirmed']
       AND substring(n.ID, 2) = '01001'
       
RETURN
    n.Date as date,
    n.Cases_New as new;
``` 

The query above will return the number of new confirmed COVID-19 cases from the county with the ID "01001" starting from 2021-02-13 to 2021-02-19.

Once you have run the query, drag and drop the scatter plot button on the menu bar onto the canvas. The button looks like the following:

![](https://i.imgur.com/XjXiY9i.png)

Now, connect the input data onto the scatter chart by clicking and dragging the connection dot on the right side. Once you have connected successfully, you will be presented with the following screen:

![](https://i.imgur.com/X2h7iCW.png) 


Select the x-axis and y-axis from the dropdown on the left side. In this particular example, we will choose 'date' as the x-axis and 'new' as the y-axis. 


