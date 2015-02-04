# Install the plugin
Log in to your APEX workspace and change to the application where you want to install this plugin. Open "shared components" and click on "Plugins". Click on "import" and select the plugin file you have already downloaded. Follow the installation wizard and finish the setup.

# Use APEXC3
## Create a new region
Open the APEX page in your application where you want to create a new APEXC3 region. Click on "create new region" and select "Plugin" as region type. Select "APEXC3" as plugin and proceed.
NOTE: You have to select a region template which contains a region ID!

### Define Source
If you have the Oracle demo tables installed, you can use the following SQL statement to create a demo chart with two values:

`select `

  `CUSTOMER_ID`
`, sum(ORDER_TOTAL) as "Customer_Total_Orders"`
`, avg(ORDER_TOTAL) as "Customer_Avg_Orders"`

`from DEMO_ORDERS`

`group by CUSTOMER_ID order by 2 desc`

### Customize Plugin Settings
The final page in this creation wizard contains a lot of adjustments for your new region. Most of them can be changed as you want. Some of them are a bit tricky. If you want to know what is this setting for, click on the label to open a modal help dialog.

#### 1. Height:
Change the height of your chart to a specific value. 900 (px) is default at the moment. If you need smaller charts, adjust it. Use a numeric value.

#### 2. Width:
The default value is NULL. If you keep the default value, the plugin will use the width of it's parent element. So, if you put it in a region which has a width of 800px, your chart will use this setting as width. If you want to create a responsive chart: Keep width at NULL.

#### 3. Display Labels
Set "Yes" to show labels for each entry in your chart. Default is "No". If set to "No", labels will be hidden. Labels will be shown above your chart's values. If you have tooltips enabled, you must not display labels. For printing it could be better to display labels.

#### 4. Select X axis column
If your SQL statement contains a column for labels of X axis data points you are able to set it. All of this columns containing values will be used to set the names of your X axis points. In our example above we would select `CUSTOMER_ID` as label. I know that an ID is not the best way to label something. But you are able to join the `CUSTOMERS` table and display the `COSTUMER_NAME` in your statement.

#### 5. Category Label for X axis
Enter a short description which will be added to your X axis. This label will be displayed behind the labels for ticks of your X axis.

#### 6. Category Label for Y axis
Enter a short description which will be added to your Y axis. This label will be displayed behind the labels for ticks of your Y axis.

#### 7. Show Grid for X axis
Display X axis grid in your chart. If set to "Yes", your chart will contain light grid lines for your X axis. "No" is the default setting for X axis. If you want to create a modern, clean chart you should keep it on "No".

#### 8. Show Grid for Y axis
Display Y axis grid in your chart. If set to "Yes", your chart will contain light grid lines for your Y axis. "Yes" is the default setting for Y axis. If you want to create a modern, clean chart you should set it to "No". "Yes" is a good compromise between clean design and readability.

#### 9. Insert group by columns
You can define column groups to create stacked chart values. You can create an unlimited number of groups. But you have to use a specific syntax to define your groups:

`['your_column_1', 'your_column_2']`

Each new group must start with [ and end with ]. Each of your listed columns must be written in exactly the same way you defined them in your SQL statement. Your columns must be put in ' and separated by ,

If you have more than one group it will look like this:

`['your_column_1', 'your_column_2'],`
`['your_column_3', 'your_column_4', 'your_column_5']`

#### 10. Use rotated axis
Your chart can be rotated. If you don't want your bars to rise up to the sky, you can make them grow to the right. Just select "Yes" to make this chart rotate by 90° to the right. This is not working with all chart types.

#### 11. Legend Position
Set the position of your chart's legend. Possible values are Bottom, Right and Inset.
Bottom means, your charts legend will be shown below your chart. This will reduce the height.
Right means, your charts legend will displayed on the right side of your chart. This will reduce the width (default setting).
Inset displays the charts legend inside the chart on the top left corner. Use inset only if the legend is small. Otherwise it can overlay your values.

#### 12. Display Tooltips
Enable Tooltips for each entry in your chart. Values wil be displayed in tooltips. If set to "yes" your tool tips will appear when hovering a value. By default the tooltips will be rendered "grouped".

#### 13. Select Primary Chart Type
Change this value if you want to use a different default draw style than Bar. Bar is the initial style for chart series. You can set up different styles for non default columns. Take care: Some of these chart types are made for specific data input:

##### 13.1 General Chart Types
- Bar
- Line
- Spline
- Area
- Area-Spline
- Scatter
This types take every input and display it in different styles. All data will be rendered.

##### 13.2 Percentage Chart Types
- Pie
- Donut
This types will take every input but will display an overall percentage per column. You should use it for comparing different values with the same meaning like "number of sales in different regions"

##### 13.3 Target achievement
- Gauge
This chart type renders only one value compared to 100%. You can use the following SQL statement as region source to see a demo:

`select 'My sales achievement' as Label, 42 as MyValue from dual`

You can use also an ITEM_VALUE as source for your value.

#### 14. Use individual chart type for columns
Default is "no". If you keep the default, all of your columns (in our example: Total_orders and avg_orders) will be rendered as defined in 13 (Select Primary Chart Type). If you want to display "Customer_Total_Orders" as bar chart and "Customer_Avg_Orders" as line, you need to change this setting to "Yes" and start reading the next headline.

#### 15. Add individual column / chart type definition
In this text field you are able to place your own column types. You can describe as many columns as you want. The structure must always be in this way:

`your_column_name1: 'line',`

For our example:

`Customer_Total_Orders: 'line',`

You can use the following chart types:
- bar
- line
- spline
- area
- area-spline
- scatter

Be careful with column names! They MUST be written exactly in the way you wrote them in your SQL statement (case sensitive).

If you have trouble using the individual chart types try one these hints:
- did you use exactly the column name like in your SQL statement?
- does your column name contain SPACES? - If yes: Replace them in your SQL statement and in your individual chart type list with "`_`". Space is not allowed in this syntax. If you use "`_`" in column names, the plugin will translate it to space in the user interface.
- did you use one of the listed chart types and wrote it correctly?