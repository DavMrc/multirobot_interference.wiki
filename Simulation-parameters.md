All the parameters for the simulation are saved in `params/config.yaml`. They are loaded into Python scripts using the **yaml module**.  

## Topics parameters
All the parameters for the simulation are saved in `params/config.yaml`. They are loaded into Python scripts using the **yaml module**.  

## Topics parameters
|Topic name|Namespace|Message type|Description|
|--|--|--|--|
|`robot_state`|`/robot_N`|package-defined `RobotState`|where each robot's state is published|
|`robot_topopath`|`/robot_N`|package-defined `RobotTopopath`|planner sends the topological path to a robot in this topic|
|`interest_points`|`/`|package-defined `ToponavIpoint`|where the infos about interest points are saved|
|`afference`|`/robot_N`|package-defined `DestinationDebug`|**TODO**: is still used?|
|`destinations_log`|`/`|`geometry_msgs/PoseWithCovarianceStamped|where the destination states debug message are sent|
|`pose_topic`|`/robot_N`|`|where the localization system publishes the robot's pose|
|`goal_topic`|`/robot_N`|`geometry_msgs/PoseStamped`|where the navigation system subscribes for navigation goals|
|`make_plan`|`/robot_N`|`nav_msgs/GetPlan`|service of the navigation system that responds with the list of the points from point A to point B|
|`namespaces_topic`|`/`|**none**|where all the robots' namespaces have to be published|