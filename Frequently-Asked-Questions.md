### Why are there multiple branches of this SDK?
***

The creators of the Oculus SDK have released multiple versions of the SDK. This attempts to emulate that versioning system by creating branches related to it.

### Why is the screen dark when running OculusWorldDemo with rosrun ros_ovr_sdk OculusWorldDemo?
***

Unfortunately, OculusWorldDemo is built in such a way that the assets for the OculusWorldDemo can't be found when executing the file from the Release directory. ROS runs the OculusWorldDemo from somewhere where the demo cannot find the assets file, meaning that the demo starts out dark.
[The Oculus Forums](https://forums.oculus.com/viewtopic.php?t=8064) have noted a similar problem with earlier releases.

### Can this be installed instead of just built in Catkin?
***

This capability hasn't been tested yet. Currently, the SDK files compile into the devel folder.

### Does this support other languages, such as Java or Python?
***

This only supports the languages that the Oculus SDK 0.5.0.1 supports. It has not been tested with non-c++ applications.

### How do I start using this?
***
Check out the setup instructions here: <https://github.com/OSUrobotics/ros_ovr_sdk/wiki/Setup-Instructions>.

### Are there any existing examples packages that use this?
***

Yes, in fact: 
* [A modified version of Oculus Rviz Plugins](https://github.com/OSUrobotics/oculus_rviz_plugins) uses it.