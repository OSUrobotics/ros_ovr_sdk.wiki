### Why is the screen dark when running OculusWorldDemo with rosrun ros_ovr_sdk OculusWorldDemo?
***
Unfortunately, OculusWorldDemo is built in such a way that the assets for the OculusWorldDemo can't be found when executing the file from the Release directory. ROS runs the OculusWorldDemo from somewhere where the demo cannot find the assets file, meaning that the demo starts out dark.
[https://forums.oculus.com/viewtopic.php?t=8064](The Oculus Forums) have noted a similar problem with earlier releases.

### Does this support other languages?
***
This only supports the languages that the Oculus SDK 0.5.0.1 supports. It has not been tested with non-c++ applications.
