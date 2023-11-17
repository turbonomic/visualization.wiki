We'll show an example of how to create a query referencing data from the "Entity Metrics Worksheet". Specifically, we'll create an Answer that shows the top 50 most utilized VMs by vMem 95th percentile.<br>
<p align="center">
<img src="https://github.com/turbonomic/visualization/assets/30292381/792aa313-466e-4d08-b2a5-205994061f44" width="1000">
<img src="https://github.com/turbonomic/visualization/assets/30292381/c857a821-7d96-4721-abdf-c2305b685bb1" width="800">

</p>

1. Login to Thoughtspot.
2. Click on the `Search data` button on the top.<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/c7baad37-e9c4-4636-9e31-3d92c457f7c3" width="600">
3. On the left, locate the `Sources` section. Click on the wrench to select a source.<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/96c9454f-b503-4cf7-ae19-ce909a62f18c" width="350">
4. In the Worksheets section, check the box for the `Entity Metrics` worksheet. Click Done.<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/1ca30af8-39b5-4268-9589-5d13e617b8a1" width="600">
5. Let's add some filters first to help speed up the query.
   1. On the left-hand side, hover your mouse over `Datetime (UTC)` and click the filter icon.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/1163c1fd-3022-4e66-aa76-740b05d81c12" width="300">
   2. From the drop-down, select `Last`. Then fill out `30` and `Days`. Click `Apply`.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/e85f4c17-2cd3-4136-87e9-d7528af90ef5" width="600">
   3. In the query bar at the top, type `virtual_machine`. A drop-down will appear with suggested filters, click the `virtual_machine` for `Entity Type in Entity Metrics`.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/f326f138-5117-49db-b161-c50df537f394" width="500">
   4. In the query bar at the top, type `vmem`. A drop-down will appear with suggested filters, click the `vmem` for `Metric Type in Entity Metrics`.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/33fb41c2-5afe-4855-81db-2128e84aa195" width="600">
6. Now let's add some columns to our query. On the left-hand side, double-click on the following columns to add them to the query box at the top:
   - `Name` - the name of the VM
   - `Metric Type` - the metric name<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/a8d20a65-5cfe-4a57-bdf9-7cbc4bfa0642" width="800">
7. Now let's plot a few different utilization values. 
   1. In the query bar at the top, type `average Utilization`. A drop-down will appear with suggested values, click the `Utilization` from `Entity Metrics`.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/a0c46889-9ab1-4fa5-80b9-e568207fbe64" width="800">
   2. In the query bar at the top, type `max Utilization`. A drop-down will appear with suggested values, click the `Utilization` from `Entity Metrics`.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/99e8f064-eefb-4149-b9ac-4fc31c88b2ca" width="850">
8. Now let's add a formula that converts the latest vMem value from KB to GB for better legibility. 
   1. On the left-hand sidebar, locate `Formulas` and click the `+` button.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/af5c35f1-6ce6-47e3-b47b-87fddfb83073" width="250">
   2. In the `Formula name` box, type:<br>`Latest Capacity (GB)`.<br>
   3. In the formula box, type the following:<br>`if (group_max(Datetime (UTC))=Datetime (UTC)) then if(Metric Type ='vmem') then Capacity/1024/1024 else Capacity else null`<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/e2075cf4-7882-464d-9222-c6330fb1d152" width="800">
   4. Click `Save`
9. Now let's add a formula that calculates the 95th Percentile.
   1. On the left-hand sidebar, locate `Formulas` and click the `+` button.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/391bdb71-582a-4c85-acc8-2475be542264" width="250">
   2. In the `Formula name` box, type:<br>`95th Percentile`.<br>
   3. In the formula box, type the following:<br>`percentile(Utilization,95,'asc')`<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/338337ce-b506-49b2-9434-62587750acf8" width="800">
   4. Click `Save`
10. Now let's sort and filter to show the Top 50 vMem consumers by 95th percentile. In the query box at the top, type:<br>`top 50 by 95th Percentile`.<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/f90f66c4-84e0-4aaf-ba14-e4da9ae1dac0" width="1000">
11. For legibility, let's set the Number format to be a "percentage" for the 95th Percentile column. 
    1. Hover over the `95th Percentile` column and click the three dots > click `Number Format`<br>
       <img src="https://github.com/turbonomic/visualization/assets/30292381/ca359a2f-4907-4d1b-9028-a6f463dbeace" width="500">
    2. In the right sidebar, in the `Category` drop down, select `Percentage`.<br>
       <img src="https://github.com/turbonomic/visualization/assets/30292381/5154bea9-a1c5-4b6c-9eda-922dc2ca7438" width="350">
12. Now let's save this visualization (ThoughtSpot terminology: "Answer"). Click on the `More` icon (three dots) and select `Save`.<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/43542757-3d89-406d-a9af-5fb3ad4a76dc" width="350">
13. Provide a `Name` and `Description` for your visualization and then click `Save Answer`.
    - Name: `Top 50 VMs by VMem 95th Percentile`
    - Description: `Plotting: Max, 95P, Average`<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/7126ffc9-4c7e-4152-a1f5-5143eddf237c" width="450">
14. You can export the table as a XLSX, CSV, or PDF by click on the `More` icon (three dots) and selecting `Download` > `XLSX|CSV|PDF`.<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/46fd1e0e-b578-4ab8-bc23-13a2ace4655a" width="450">
15. You now have a table showing the Top 50 VMs by vMem utilization. Continue to the optional steps to visualize this on a chart.<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/c857a821-7d96-4721-abdf-c2305b685bb1" width="800">
16. **Optional**: Visualization and Legibility Improvements
    1. To visualize the difference between a VM's Maximum, 95th Percentile, and Average vMem values, let's switch to the chart View. Click on the `View Chart` icon beneath the query bar.<br>
       <img src="https://github.com/turbonomic/visualization/assets/30292381/06b0c777-0fae-4b8d-b54c-96e9deccde40" width="350">
    2. A default visualization will appear. Let's make some modifications. Click on the `Change visualization` icon on the right and select `Column`.<br>
       <img src="https://github.com/turbonomic/visualization/assets/30292381/3b8d71b7-fe93-4009-bc15-b5df8d6dd69f" width="350">
    3. Click on the `Edit chart configuration` (gear) button on the right.<br>
       <img src="https://github.com/turbonomic/visualization/assets/30292381/6d958bfd-0e24-4c04-988d-33ae4bf3a57e" width="350">
    4. Drag the entities according to the following organization:
       - X-axis
         - `Name`
       - Y-axis
         - `Maximum Utilization`
         - `95th Percentile`
         - `Average Utilization`
       - Slice with color
         - Leave empty
       - Not visualized
         - `Metric Type`
         - `Latest Capacity (GB)`<br>
       <img src="https://github.com/turbonomic/visualization/assets/30292381/4b8cedd0-5054-483b-b200-93cc63595900" width="350">
    5. Click `Apply`
    6. For legibility, if any Y-axis legends are plotted on the right, you can position them on the left by clicking on the Y-axis title drop-down > `Position` > `Left`<br>
       <img src="https://github.com/turbonomic/visualization/assets/30292381/9744e865-817a-4066-86ab-9822d2df43ac" width="400">
    7. For legibility, set the maximum Y-axis values to be 125% (1.25). 
       1. Click on one of the y-axis title drop-down menus > `Edit`.<br>
          <img src="https://github.com/turbonomic/visualization/assets/30292381/f30ffb7e-9ea2-4646-b8f0-54ba0e4f1bdf" width="250">
       2. In the `Max` text box, type `1.25`<br>
          <img src="https://github.com/turbonomic/visualization/assets/30292381/c13c18cb-65af-4b7e-983a-cc9dd278b833" width="250">
       3. Repeat for all 3 y-axis (Max, 95th Percentile, Average)
    8. For legibility, add X-axis and Y-axis gridlines. Click on the `Edit chart configuration` (gear) button on the right > select the `Settings` tab > check the boxes for `X-axis gridlines` and `Y-axis gridlines`.<br>
       <img src="https://github.com/turbonomic/visualization/assets/30292381/bdbedc7a-4ef8-4e08-92ba-c5ec1e979aec" width="350">
    9. Now let's save this visualization again. Click on the `More` icon (three dots) and select `Save`.<br>
       <img src="https://github.com/turbonomic/visualization/assets/30292381/c513ac1b-0b8e-4bfa-8d20-43f7afb50c8f" width="350">
17. Your query and visualization are complete! You can now see the Top 50 VMs by vMem utilization.<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/792aa313-466e-4d08-b2a5-205994061f44" width="900">