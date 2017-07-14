
In order to have more realistic environments for robotics scenarios, Gazebo is capable of using 3D terrain heightmaps created from greyscale images. This guide runs through the process of creating such heightmaps and using them in Gazebo.

(This tutorial is heavily based on this video: https://vimeo.com/58409707)

## What You'll Need

This tutorial was performed on a computer running Ubuntu 16.04 LTS and Gazebo 7

The GNU Image Manipulation Program (GIMP) was used for editing the grayscale image. If you do not already have it, [install](https://help.ubuntu.com/community/TheGIMP) it on your machine.

## Download Real-World Terrain Data

Several sites exist to download terrain data, but this tutorial will use the [terrain.party](https://terrain.party/) site because it is much simpler than some of the alternatives.  Although originally intended for a video game, it nonetheless outputs a greyscale image of real-world terrain with a fair degree of control over the size and placement of the desired area. (Warning: these images are 16-bit, which is not allowed by Gazebo; you will need to convert them to 8-bit images.)

On the site, you will see a box on a world map. To place the box, you can either manually drag it to the desired position or use the search icon to move it to a certain location. On the right side of the screen is the scaling function, which can be used to expand or contract the size of the box; the size of the box is limited to 8km x 8km minimum and 60km x 60km maximum. (Note: the grids inside the box are only relevant to the video game, and can be ignored for our needs)

![alt text](https://github.com/AS4SR/general_info/blob/master/pictures/terrain_party.png "Terrain Party")

When the box is in the desired position, you can click the "export" button on the right side of the screen and select a name for the area. The data that you receive will include grayscale images of the terrain from several sources, as well as a readme explaining the data-sources, elevation range, and any adjustments made (again, game-related stuff can be ignored).

## Creating a Greyscale Image

Now you can open up the greyscale image you want to use in Gimp. 

In order for Gazebo to use a greyscale as a heightmap, it must meet three conditions:
1. The height and width must be equal (luckily, terrain party already did this for us)
1. The size of a side must satisfy pixels = 2^n-1, n = 1,2,3,...
Based on these, the grayscale can be of sizes 3 pixels x 3 pixels, 5 pixels x 5 pixels, 7 pixels x 7 pixels,....
(129 x 129, 257 x 257, 513 x 513 are good sizes)
1. The image must be an 8-bit image (pixels of type uint8)

It is therefore necessary to resize our image. This can be done through: right click menu --> `image` --> `scale image...`

![alt text](https://github.com/AS4SR/general_info/blob/master/pictures/gimp.png "Gimp")

The image can then be saved by right click menu --> `file` --> `export as...`, and exporting it to the desktop as "YOURFILENAME.png". You can then exit gimp.

Note: gimp seems to automatically save the image as an 8-bit integer if you follow the above steps. Be careful, though, as not all image editors seem do this.

## Creating a Gazebo Model File

Open up a terminal and change the directory to gazebo's model directory:

    cd .gazebo/models

The easiest way to create a new model is to copy an existing model, and then modify it. The best model in the directory to do this with is `ground_plane`:

    cp -r ground_plane/ YOURFILENAME

Go into the directory and list the files within:

    cd YOURFILENAME/
    ls

Two of the files in this directory should be `model.config` and `model.sdf`. First open up `model.config` in a text editor and change the meta information contained within to something appropriate for this model. It is important to note that the entry in the `<name>` space will be the name that appears in Gazebo's model menu. When you're done, save and close the file.

Next we need to modify `model.sdf`. Within the file at this point is the collision and visual definitions of the ground_plane model (standard to SDF and URDF files) from which we copied it. These are significantly different from what we need for a heightmap, and so we will need to copy from a more appropriate source. Enter the following into the terminal:

    cp /usr/share/gazebo-7/worlds/heightmap.world model.sdf

When you open `model.sdf`, you will need to delete several portions that are not part of the heightmap defintion. Delete the `<world>` items (both at the beginning and the end), the entire `<include>` block, and all of the `box` objects. When you are done, the file will look like this:

    <?xml version="1.0" ?>
    <sdf version="1.5">
        <model name="heightmap">
          <static>true</static>
          <link name="link">
            <collision name="collision">
              <geometry>
                <heightmap>
                  <uri>file://media/materials/textures/heightmap_bowl.png</uri>
                  <size>129 129 10</size>
                  <pos>0 0 0</pos>
                </heightmap>
              </geometry>
            </collision>
            <visual name="visual_abcedf">
              <geometry>
                <heightmap>
                  <use_terrain_paging>false</use_terrain_paging>
                  <texture>
                    <diffuse>file://media/materials/textures/dirt_diffusespecular.png</diffuse>
                    <normal>file://media/materials/textures/flat_normal.png</normal>
                    <size>1</size>
                  </texture>
                  <texture>
                    <diffuse>file://media/materials/textures/grass_diffusespecular.png</diffuse>
                    <normal>file://media/materials/textures/flat_normal.png</normal>
                    <size>1</size>
                  </texture>
                  <texture>
                    <diffuse>file://media/materials/textures/fungus_diffusespecular.png</diffuse>
                    <normal>file://media/materials/textures/flat_normal.png</normal>
                    <size>1</size>
                  </texture>
                 <blend>
                    <min_height>2</min_height>
                    <fade_dist>5</fade_dist>
                  </blend>
                  <blend>
                    <min_height>4</min_height>
                    <fade_dist>5</fade_dist>
                  </blend>
                  <uri>file://media/materials/textures/heightmap_bowl.png</uri>
                  <size>129 129 10</size>
                  <pos>0 0 0</pos>
                </heightmap>
              </geometry>
            </visual>
          </link>
        </model>
    </sdf>

Next, you will need to add the appropriate `<uri>` and `<size>` for the heightmap. In both the collision and visual definitions, change the `<uri>` so that it points to the model folder (don't worry that we don't yet have a `/materials/textures/` path and the greyscale is not yet in the directory), and change the `<size>` to the desired size (in meters) for the simulation; the third number is the elevation of the highest point:

    <uri>model://YOURFILENAME/materials/textures/YOURFILENAME.png</uri>
    <size>YOURSIZE1 YOURSIZE2 YOURHEIGHT</size>

(Note: the two sizes here do not have to match)

Now we will move the greyscale image into the correct location. Create the `materials/textures` directory and move the greyscale image into it:

    mkdir -p materials/textures/ 
    mv ~/Desktop/YOURFILENAME.png materials/textures

## Open in Gazebo

Now we can try to load it into Gazebo. Run gazebo:

    gazebo

In the insert tab on the right side of the screen, find your model. 

![alt text](https://github.com/AS4SR/general_info/blob/master/pictures/insertbar.png "Model Location")

When you find it, click its name and then click in the simulation window. The model will then spawn into the world (this may take a while depending on the size of your heightmap). You should now have a terrain heightmap in your Gazebo world.
    
![alt text](https://github.com/AS4SR/general_info/blob/master/pictures/final.png "Mill Creek Valley")

## Other:

### Latitude-Longitude conversion to x-y-z cartesian local coordinates
Short answer is that there are two main libraries for handling this with ROS:
* [geodesy](http://wiki.ros.org/geodesy)
* [gps_common](http://wiki.ros.org/gps_common)
See [this post](http://answers.ros.org/question/50763/need-help-converting-lat-long-coordinates-into-meters/) for more details.