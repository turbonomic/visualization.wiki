We'll show an example of how to create a query referencing data from the "Entity Metrics Worksheet". Specifically, we'll create an Answer that shows the top 50 most utilized VMs by vMem 95th percentile.<br>
<p align="center">
<img src="https://github.com/turbonomic/visualization/assets/30292381/cfbdf227-8746-4cdd-96fa-7a21b14f90c4" width="800">
<img src="https://github.com/turbonomic/visualization/assets/30292381/740cbaca-452c-4209-a1ca-a570116c80d8" width="500">

</p>

1. Login to Thoughtspot.
2. Click on the `Search data` button on the top.<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/c7baad37-e9c4-4636-9e31-3d92c457f7c3" width="600">
3. On the left, locate the `Sources` section. Click on the wrench to select a source.<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/96c9454f-b503-4cf7-ae19-ce909a62f18c" width="200">
4. In the Worksheets section, check the box for the `Entity Metrics` worksheet. Click Done.<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/1ca30af8-39b5-4268-9589-5d13e617b8a1" width="400">
5. Let's add some filters first to help speed up the query.
   1. On the left-hand side, hover your mouse over `Time` and click the filter icon.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/4c36376b-e8ec-4140-8f3b-4e074a0da429" width="250">
   2. From the drop-down, select `Last`. Then fill out `30` and `Days`. Click `Apply`.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/3dd9f243-ce9b-4a87-b90c-61fee5df647c" width="400">
   3. In the query bar at the top, type `virtual_machine`. A drop-down will appear with suggested filters, click the `virtual_machine` for `Entity Type in Entity Metrics`.
   4. In the query bar at the top, type `vmem`. A drop-down will appear with suggested filters, click the `vmem` for `Metrics Type in Entity Metrics`.
6. Now let's add some columns to our query. On the left-hand side, double-click on the following columns to add them to the query box at the top:
   - `Name` - the name of the VM
   - `Metric Type` - the metric name
7. Now let's plot a few different utilization values. 
   1. In the query bar at the top, type `average Utilization`. A drop-down will appear with suggested values, click the `Utilization` from `Entity Metrics`.
   2. In the query bar at the top, type `max Utilization`. A drop-down will appear with suggested values, click the `Utilization` from `Entity Metrics`.
8. Now let's add a formula that converts the latest vMem value from KB to GB for better legibility. 
   1. On the left-hand sidebar, locate `Formulas` and click the `+` button.
   2. In the `Formula name` box, type `Latest Capacity (GB)`.
   3. In the formula box, type the following: `if (group_max(Time) = Time ) then if (Metric Type = 'vmem') then Capacity/1024/1024 else Capacity else null`
   4. Click `Save`
9. Now let's add a formula that calculates the 95th Percentile.
   1. On the left-hand sidebar, locate `Formulas` and click the `+` button.
   2. In the `Formula name` box, type `95th Percentile`.
   3. In the formula box, type the following: `percentile(Utilization,95,'asc')`
   4. Click `Save`
10. Now let's sort and filter to show the Top 50 vMem consumers by 95th percentile. In the query box at the top, type `top 50 by 95th Percentile`.
11. For legibility, let's set the Number format to be a "percentage" for the 95th Percentile column. 
    1. Hover over the `95th Percentile` column and click the three dots > click `Number Format`
    2. In the right sidebar, in the `Category` drop down, select `Percentage`.
12. Now let's save this visualization (ThoughtSpot terminology: "Answer"). Click on the `More` icon (three dots) and select `Save`.
13. Provide a `Name` and `Description` for your visualization and then click `Save Answer`.
    - Name: `Top 50 VMs by VMem 95th Percentile`
    - Description: `Plotting: Max, 95P, Average.`
14. You can export the table as a XLSX, CSV, or PDF by click on the `More` icon (three dots) and selecting `Download` > `XLSX|CSV|PDF`. 

Optional Visualization:
1. 
