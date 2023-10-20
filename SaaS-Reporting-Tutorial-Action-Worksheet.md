We'll show an example of how to create a query referencing data from the "Actions Worksheet". Specifically, we'll create an Answer that shows the actions Turbo has executed over the past 30 days.<br>
<p align="center">
<img src="https://github.com/turbonomic/visualization/assets/30292381/58567b93-c591-4da2-989b-1cbac8ff3efd" width="800">
</p>


1. Login to Thoughtspot.
2. Click on the `Search data` button on the top.<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/c7baad37-e9c4-4636-9e31-3d92c457f7c3" width="600">
3. On the left, locate the `Sources` section. Click on the wrench to select a source.<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/96c9454f-b503-4cf7-ae19-ce909a62f18c" width="200">
4. In the `Worksheets` section, check the box for the `Actions` worksheet. Click `Done`.<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/ec9bfe03-27c0-4ce1-846a-954dbce5718d" width="400">
5. Let's add some filters first to help speed up the query. 
   1. On the left-hand side, hover your mouse over `Datetime (UTC)` and click the `filter` icon.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/26610066-4abf-4abf-bcc1-239285b9fa49" width="250">
   2. From the drop-down, select `Last`. Then fill out `30` and `Days`. Click `Apply`.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/51083bbc-50ab-46d9-8a1d-37f9024c9583" width="500">
   3. On the left-hand side, hover your mouse over `State` and click the `filter` icon.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/17bce271-2502-4201-bef8-ff1a2f50ceb2" width="250">
   4. A list of possible "states" will appear. Check the box for `SUCCEEDED`. Click `Apply`.<br>
      <img src="https://github.com/turbonomic/visualization/assets/30292381/8c7f094c-931d-43fb-9fd3-f0390b4a2ee7" width="350">
6. Now let's add some columns to our query. On the left-hand side, double-click on the following columns to add them to the query box at the top:
   - `Datetime (UTC)` - when an action was executed
   - `Description` - a brief description of what the action was
   - `Type` - the type of action taken (move, resize, delete, etc)
   - `Target Type` - the entity the action was taken on (vm, container pod, volume, etc)
   - `Environment` - the environment where the entity lives (cloud, on-prem, hybrid)<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/114d22a7-ef0a-4f00-a6e8-79eb8591b3c8" width="800">
7. To run the query, click `Go` in the top right corner. Data should now populate in the table showing all the actions that succeeded in the last 30 days.<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/cb4f20da-cf28-420f-8e0e-9e35257f7ff2" width="800">
8. By default, the `Datetime (UTC)` is showing the data by Month-Year. Let's change that to show the day the action was executed. In the query bar at the top, type `daily` and click `Go`.<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/c8b6b05e-6c1b-4ffe-ab68-577f42257d61" width="650">
9. In order to visualize this data, we need to add a metric. In the query bar at the top, type `unique count id` and click `Go`.<br>
   <img src="https://github.com/turbonomic/visualization/assets/30292381/cd99aec7-e0f8-431e-a863-d69a92fc69e2" width="900">
10. Now let's take these query and add a visualization. Click on the `View Chart` icon beneath the query bar.<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/18cb558e-6f16-4c78-9613-87ce6310a7bb" width="400">
11. A default visualization will appear. Let's make some modifications. Click on the `Change visualization` icon on the right.<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/645fa3a6-9129-4085-b33f-ef42498889d3" width="350">
12. Select `Stacked Column`.<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/cbcbcdb3-870d-4342-88ff-fd7d767509f6" width="300">
13. Click on the `Edit chart configuration` (gear) button on the right.<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/8d3810ae-6afb-4c3f-82e6-cb0795bda30c" width="300">
14. Drag the entities according to the following organization:
    - X-axis:
      - `Daily Datetime (UTC)`
    - Y-axis:
      - `Unique Count Id`
    - Slice with color:
      - `Environment`
      - `Target Type`
      - `Type`
    - Not visualized
      - `Description`<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/4e6cda16-49dd-4eb5-8ec9-696cf35aeba6" width="250">
15. Click `Apply`
16. Your query and visualization are complete! You can now see the trend of executed actions over the last 30 days organized by Environment, Entity Type, and Action Type.<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/59f56367-4ee7-4bab-b4da-47f5e5f3f07f" width="700">
17. Now let's save this visualization (ThoughtSpot terminology: "Answer"). Click on the `More` icon (three dots) and select `Save`.<br>
    <img src="https://github.com/turbonomic/visualization/assets/30292381/811cec07-9fe5-4c21-bf46-d439260d441d" width="350">
18. Provide a `Name` and `Description` for your visualization and then click `Save Answer`.
    - Name: `Action Execution Trend`
    - Description: `Actions executed in the last 30 days organized by Environment, Entity Type, and Action Type.`
    <img src="https://github.com/turbonomic/visualization/assets/30292381/28c06607-8191-4c78-b373-89d64f3992cd" width="400">
