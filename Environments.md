As of the first release of this package, **three different environments** have been provided.  

### HOUSE
![house](https://user-images.githubusercontent.com/45066379/75609172-a686b980-5b06-11ea-990c-26938b545386.jpg)  

### OFFICE
![office](https://user-images.githubusercontent.com/45066379/75609184-bef6d400-5b06-11ea-86f2-f97100ac88df.jpg)  

### CONDO_FLOOR
![condo](https://user-images.githubusercontent.com/45066379/75609205-d766ee80-5b06-11ea-9a8d-aa45b4f39e60.jpg)  

All the files pertaining to an environment are contained under the folder `envs/$(env_name)/`. These files are:  
* **metric.pgm**: the metric map of the environment
* **metric.yaml**: the yaml file of the metric map
* **topomap.tpg**: the topological representation of the metric map. To understand how to create topological maps, see the section #TODO
* **visualiseimage.png**: a joint image that shows both the metric map and the interest points defined in it.
* **world.world**: the .world file used by Gazebo to load the physics of the environment
* **adjlist.txt**: the adjacency list of the environment, representing a node and its neighbours. It is a necessary input for the topological planner
