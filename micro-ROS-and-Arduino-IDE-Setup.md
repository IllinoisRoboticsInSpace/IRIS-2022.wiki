# Arduino Desktop Setup
## Install Arduino IDE
* Download the Arduino Software from here: https://www.arduino.cc/en/software
* Extract the folder and run the `install.sh` script

## Configure Arduino IDE for Due
* Follow this link to download the Due Board: https://www.arduino.cc/en/Guide/Cores
* Download the Arduino SAM Boards (32-bit ARM Cortex-M3)
* Select Due board in IDE by going to Tools > Boards
* Make sure the Arduino is plugged into its programming port and select Due Programming Port under Tools > Port

## Running the Blink Sketch
* In the IDE, go to File > Examples > Basic > Blink
* Press the Arrow button in the upper left hand corner to upload to the Arduino
* If you run into an error that says there is an error opening a serial port, follow the instructions at the bottom of this page: https://www.arduino.cc/en/guide/linux. 
YOU MUST RESTART THE VM INSTEAD OF LOGGING IN AND OUT FOR THE CHANGES TO TAKE PLACE

***

# micro-ROS
* Follow this link to download micro-ROS and create a publisher subscriber: https://micro.ros.org/docs/tutorials/core/first_application_linux/
## Teensy with micro-ROS
* Follow this link to patch the Arduino to support micro-ROS library: https://github.com/micro-ROS/micro_ros_arduino/tree/foxy
* To find the folder with `platform.txt` for SAM boards, go to Home -> .arduino15 -> packages -> hardware -> sam 
* Follow the instructions at the end of this page to make the Arduino publish to a topic and read the messages on your computer: https://micro.ros.org/docs/tutorials/core/teensy_with_arduino/
