As of the first release of this package, **three different environments** have been provided.  
All the files pertaining to an environment are contained under the folder `envs/$(env_name)/`.  

## Example of files
* **metric.pgm**: the metric map of the environment
* **metric.yaml**: the yaml file of the metric map
* **topomap.tpg**: the topological representation of the metric map. To understand how to create topological maps, see the section [creating a topological map](https://github.com/DavMrc/multirobot_interference/wiki/Creating-a-topological-map) of the wiki.
* **visualiseimage.png**: an image that shows both the metric map and the interest points defined. It is created after creating/editing the topological map of an environment.
* **world.world**: the .world file used by Gazebo to load the physics of the environment
* **adjlist.txt**: the adjacency list of the environment, representing a node and its neighbours. It is a necessary input for the topological planner

## Add a new environment
To add a new environment:
1. create a subfolder under `envs/`. **The name of the subfolder will be the name of the environment** that you'll have to use from now on.
2. In the subfolder, add  
    * a file named `metric.pgm` that represents the metric map of the environment (you can map a new environment using ROS package gmapping)
    * a file named `metric.yaml` that also comes after mapping the environment with gmapping
    * a file named `world.world` required by Gazebo. You can read more on how to create a world file for Gazebo based on the `metric.pgm` file at this [webpage](http://gazebosim.org/tutorials?cat=build_world&tut=building_editor#Overview)
3. [Create a topological map of the environment](https://github.com/DavMrc/multirobot_interference/wiki/Creating-a-topological-map). When finished, the topological map, the adjacency list and the `visualiseimage.png` will be added under `envs/YOUR_ENV_NAME/`.
4. You're now ready to use the environment in your experiments.

## Environment usage
As previously said, **an environment gets the name from the name of the subfolder of `envs/`**. In the first release, these subfolders are `house/`, `office/` and `condo_floor/`. To switch between environments, simply add an inline argument `environment:=ENV_NAME` to the shell command you're launching.  
For example, `roslaunch multirobot_interference start.launch environment:=office`.  
**If no environment is provided, the default is house**.  

## Metric maps provided
### HOUSE
![house](https://user-images.githubusercontent.com/45066379/75609172-a686b980-5b06-11ea-990c-26938b545386.jpg)  

### OFFICE
![office](https://user-images.githubusercontent.com/45066379/75609184-bef6d400-5b06-11ea-86f2-f97100ac88df.jpg)  

### CONDO_FLOOR
![condo](https://user-images.githubusercontent.com/45066379/75609205-d766ee80-5b06-11ea-9a8d-aa45b4f39e60.jpg)  
