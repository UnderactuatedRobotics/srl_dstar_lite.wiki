1. update vm

`$ update-vm`

2. launch simulation (double check file name)

`$ roslaunch cogrob grand_challenge_sim.launch`

3. set goal

`$ rosrun cogrob achieve-sim-goals`

Note: Anything under managed folder - Don't make any change!!!

To look at more details:

data folder:

sim-domain.pddl has the definitions of locations tasks

( achieve-sim-goals script provides the goal )

sim-map.yaml maps name to coordinates and loaded into ros param server

script folder:

look at achieve-sim-goals

For editing the map, look at the launch file.

Manually add walls under <!-- Walls -->

Also need to edit the section under <load up the truth map>

sim-grid.yaml and sim-grid.png

look at map-server documentation

Later, launch file will take parameter of the domain (wait for TA)

create own catkin_ws folder with plugin

