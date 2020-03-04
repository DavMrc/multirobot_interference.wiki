All the parameters for the simulation are saved in `params/config.yaml`. They are loaded into Python scripts using the **yaml module**.  

## Topics parameters
|Topic name|Namespace|Description|Message type|
|--|--|--|--|
|`robot_state`|`/robot_N`|where each robot's state is published|package-defined `RobotState`|
|`robot_topopath`|`/robot_N`|planner sends the topological path to a robot in this topic|package-defined `RobotTopopath`|
|`interest_points`|`/`|where the infos about interest points are saved|package-defined `ToponavIpoint`|
|`afference`|`/robot_N`|**TODO**: is still used?||
|`destinations_log`|`/`|where the destination states debug message are sent|package-defined `DestinationDebug`|
|`pose_topic`|`/robot_N`|where the localization system publishes the robot's pose|`geometry_msgs/PoseWithCovarianceStamped`|
|`goal_topic`|`/robot_N`|where the navigation system subscribes for navigation goals|`geometry_msgs/PoseStamped`|
|`make_plan`|`/robot_N`|service of the navigation system that responds with the list of the points from point A to point B|`nav_msgs/GetPlan`|
|`namespaces_topic`|`/`|where all the robots' namespaces have to be published|**none**|