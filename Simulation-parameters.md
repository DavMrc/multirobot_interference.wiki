All the parameters for the simulation are saved in `params/config.yaml`. They are loaded into Python scripts using the **yaml module**.  

## Topics parameters
|Topic name|Namespace|Description|Message type|
|--|--|--|--|
|`robot_state`|`/robot_N`|where each robot's state is published|`RobotState`|
|`robot_topopath`|`/robot_N`|planner sends the topological path to a robot in this topic|`RobotTopopath`|
|`interest_points`|`/`|where the infos about interest points are saved|`ToponavIpoint`|
|`destinations_log`|`/`|where the destination states debug message are sent|`DestinationDebug`|
|`pose_topic`|`/robot_N`|where the localization system publishes the robot's pose|`PoseWithCovarianceStamped`|
|`goal_topic`|`/robot_N`|where the navigation system subscribes for navigation goals|`PoseStamped`|
|`make_plan`|`/robot_N`|service of the navigation system that responds with the list of the points from point A to point B|`GetPlan`|
|`namespaces_topic`|`/`|where all the robots' namespaces have to be published|**none**|