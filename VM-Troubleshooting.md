## Network issue
**Problem:** linux vm isn't connecting to the internet and the internet icon no longer appears in the top right\
**Possible Solution:** `nmcli network on`
## FSCK Error on Bootup
https://askubuntu.com/questions/697190/fsck-error-on-boot-dev-sda6-unexpected-inconsistency-run-fsck-manually

## ROS2 RealSense Wrapper cannot access data
**Problem:** seeing issues along the lines of "Resource temporarily unavailable"\
**Possible Solution:** Rebuild ROS2 RealSense Wrapper from source. Refer to below and [this forum post](https://github.com/IntelRealSense/realsense-ros/issues/2068#issuecomment-918812871).

ROS2 RealSense Wrapper in Ubuntu VM MUST build from source using https://github.com/IntelRealSense/realsense-ros/tree/ros2. If you did not do this, and you are experiencing errors, run:
> #for foxy<br>
> sudo apt purge ros-foxy-realsense2-camera<br>
> sudo apt purge ros-foxy-realsense2-camera-msgs<br>
> sudo apt purge ros-foxy-librealsense2<br><br>
> #for galactic<br>
> sudo apt purge ros-galactic-realsense2-camera<br>
> sudo apt purge ros-galactic-realsense2-camera-msgs<br>
> sudo apt purge ros-galactic-librealsense2

Use commands for appropriate version. Then rebuild the ROS2 wrapper from source, NOT the ROS distribution. When step 5 (`colcon build`) fails, use `sudo apt install librealsense2-dev` and rerun `colcon build`.