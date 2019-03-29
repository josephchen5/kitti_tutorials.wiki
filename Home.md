Welcome to the kitti_tutorials wiki!

http://www.cvlibs.net/datasets/kitti/raw_data.php

export CATKIN_WS=~/catkin_ws_qt
source $CATKIN_WS/devel/setup.bash
* `sudo apt-get install synaptic`
* `sudo apt-get install gparted`
* `sudo apt-get install gedit`
## Step 1

If your node has only one or two parameters, you can set them in a launch file with the `<param>` tag:

	export CATKIN_WS=~/catkin_ws_qt
        source $CATKIN_WS/devel/setup.bash
        <launch>
		<node pkg="my_package" type="my_node" name="my_name" output="screen">
			<param name="my_parameter" value="10" />
		</node>
	</launch>