# Install the plugin
Log in to your APEX workspace and change to the application where you want to install this plugin. Open "shared components" and click on "Plugins". Click on "import" and select the plugin file you have already downloaded. Follow the installation wizard and finish the setup.

# Use APEXC3
## Create a new region
Open the APEX page in your application where you want to create a new APEXC3 region. Click on "create new region" and select "Plugin" as region type. Select "APEXC3" as plugin and proceed.
NOTE: You have to select a region template which contains a region ID!

### Define Source
If you have the Oracle demo tables installed, you can use the following SQL statement to create a demo chart with two values:

select 

  CUSTOMER_ID
, sum(ORDER_TOTAL) as "Customer_Total_Orders"
, avg(ORDER_TOTAL) as "Customer_Avg_Orders"

from DEMO_ORDERS

group by CUSTOMER_ID order by 2 desc

### Customize Plugin Settings
The final page in this creation wizard contains a lot of adjustments for your new region. Most of them can be changed as you want. Some of them are a bit tricky. If you want to know what is this setting for, click on the label to open a modal help dialog.

#### 1. Height:
Change the height of your chart to a specific value. 900 (px) is default at the moment. If you need smaller charts, adjust it. Use a numeric value.

#### 2. Width:
The default value is NULL. If you keep the default value, the plugin will use the width of it's parent element. So, if you put it in a region which has a width of 800px, your chart will use this setting as width. If you want to create a responsive chart: Keep width at NULL.


