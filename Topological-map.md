All the Python scripts used for creating a topological map come from [this external repository](https://github.com/LCAS/spqrel_navigation).  

## Creating a topological map
After having provided a new environment and its metric map (see points 1 and 2 of [this paragraph](https://github.com/DavMrc/multirobot_interference/wiki/Environments#add-a-new-environment)), run:  
`roslaunch multirobot_interference map_editor.launch environment:=ENV_NAME`  
This will bring up a GUI that lets you choose the interest points on the map. Follow the instructions printed on _STDOUT_ on how to add nodes and edges.  
Once finished, under the folder `envs/ENV_NAME/` you will find:  
1. **topomap.tpg**: the topological map of the environment, in YAML format
2. **adjlist.txt**: the adjacency list of each node
3. **visualiseimage.png**: a debug-purpose image that shows the metric map and the interest points as just defined

## Editing a topological map
Run `roslaunch multirobot_interference map_editor.launch environment:=ENV_NAME edit_mode:=true` to edit the topological map of the environment `ENV_NAME`