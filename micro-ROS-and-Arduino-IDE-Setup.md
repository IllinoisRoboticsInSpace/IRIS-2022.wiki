# Arduino IDE Setup
## Install
* Download the Arduino Software from here: https://www.arduino.cc/en/software
* Extract the folder and run the `install.sh` script (use `sudo` if you get a permission error)

## Configuring for the Arduino Due
* Follow this link to download the Due Board: https://www.arduino.cc/en/Guide/Cores
* Download the Arduino SAM Boards (32-bit ARM Cortex-M3)
* Select Due board in IDE by going to Tools > Boards
* Make sure the Arduino is plugged into its programming port and select Due Programming Port under Tools > Port

## Testing the Install
* In the IDE, go to File > Examples > Basic > Blink
* Press the Arrow button in the upper left hand corner to upload to the Arduino
* Make sure the onboard LED on the arduino is blinking
* If you run into an error that says there is an error opening a serial port, follow the instructions at the bottom of this page: https://www.arduino.cc/en/guide/linux. 
YOU MUST RESTART THE VM INSTEAD OF LOGGING IN AND OUT FOR THE CHANGES TO TAKE PLACE

***

# micro-ROS Setup
## Install
* Follow this link to download micro-ROS and create a publisher subscriber: https://micro.ros.org/docs/tutorials/core/first_application_linux/
## Patching the Arduino to use pre-processed libraries
* Follow this link to patch the Arduino to support micro-ROS library: https://github.com/micro-ROS/micro_ros_arduino/tree/foxy
* To find the folder with `platform.txt` for SAM boards, go to `~/.arduino15/packages/hardware/sam/1.6.12`
* Follow the instructions at the end of this page to make the Arduino publish to a topic and read the messages on your computer: https://micro.ros.org/docs/tutorials/core/teensy_with_arduino/
## Testing the Install
* Upload the `micro-ros_publisher` example file to the arduino
* Terminal #1(Run the micro-ros agent to translate arduino serial to ros msgs): `ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0`
* Terminal #2(View the arduino's published messages): `ros2 topic echo micro_ros_arduino_node_publisher`
* Make sure you see increasing numbers printing out when listening to the topic
