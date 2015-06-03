# Setup Instructions for ros_ovr_sdk

### Building
Move to the src directory of your Catkin workspace.

    cd ~/my_catkin_ws/src

clone this repository to the workspace:

    git clone https://github.com/OSUrobotics/ros_ovr_sdk.git

run catkin_make.

    catkin_make

Note that since Catkin is calling a Makefile as a seperate process, it may appear to freeze for a minute or so. Rest assured, it's doing its work, and won't take as long after it has built all object files.

This builds the SDK files into your workspace's devel folder, allowing it to be called by rosrun if you have run source devel/setup.bash

###Using ros_ovr_sdk with another Catkin package

Add the following line to your package.xml:

    <build_depend>ros_ovr_sdk</build_depend>
    <run_depend>ros_ovr_sdk</run_depend>

(optional) In the package's CMakeLists.txt file, add a clause for generating a message when building the SDK:

    if(NOT ros_ovr_sdk_FOUND)
        message("ros_ovr_sdk Library cannot be found.")
    endif(NOT ros_ovr_sdk_FOUND)

In the catkin_package macro, add the dependency:

    catkin_package(
     INCLUDE_DIRS include
      LIBRARIES bar
      CATKIN_DEPENDS rviz
      DEPENDS ros_ovr_sdk # Dependency for Oculus SDK
    )


Make sure you include the directory:

    include_directories(include
      ${catkin_INCLUDE_DIRS}
                ...
                ...
      ${ros_ovr_sdk_INCLUDE_DIRS} # Oculus SDK Headers
    )

And make sure your project links to the appropriate libraries:

    target_link_libraries(oculus_rviz_plugins
      ${catkin_LIBRARIES}
                ...
                ...
      ${ros_ovr_sdk_LIBRARIES} # Oculus SDK Libraries
    )

In the source file(s)/header file(s) you wish to use the Oculus Rift API calls in, include OVR_CAPI.h

    #include <OVR_CAPI.h>

