Components
Jetson Orin Nano Dev Kit
Cube+ Orange Flight Controller
Misc: GPS, Wifi Module, Antenna (controller), LiPo Batteries, Camera connected to Jetson

Connenctions
Cube+ Orange (usb port) --> Jetson Orin Nano (usb)


Software
Mission Planner
Python scripts (code for the actual competition is found in the C-UASC branch

Connect to MissionPlanner via TCP
When Jetson and Cube Orange are connected, powered fully, the Flight Controller is not discoverable via USB as the Jetson requires it, to connect to Mission Planner, we have to connect to the onboard internet connection (at the time named SARadio-2) and connect via TCP to the IP address of the Cube Pilot (10.95.1.38). The baud rate being set to 115200, unsure if the baud rate is required but that is what Mission Planner is currently set to.

Cube Orange flight controller can be connected to Mission Planner alone via USB connection.

Possible flight issues
- Make sure the GPS safety is set off, by holding down the safety button on it
- When GEOFence is enabled, GPS location is required and must be within the GEOFence boundaries to not fail arming
- Cube Pilot temperature has previously shown as a warning

Voltage Sag
When flying, it has been noticed that the amount of voltage is draining the battery a lot on use, despite the battery not actually falling to that level. The Mission Planner software might show during flight that the voltage of the battery is around 14V despite the battery returning to 15V once the flight is terminated. 
Low battery conditions are triggered when the battery voltage falls low enough below 14.4V, triggering the Bad Battery fail safe, the low battery warning can be set to something lower, however it is not safe for the battery to fall below 12V

C-UASC Scripts explanations
Directory Structure:
```
└── ./
    ├── cam_test.py: (Testing of camera functionality, testing connection, runs object detection during flight) 
    ├── check_vehicle_connection.py (tests mavconnect connection to ensure jetson - flight controller connection)
    ├── config_new.yaml
    ├── config_relative.yaml
    ├── test_object_detection_relative.py (testing of camera functionality, testing connection, runs object detection during flight, including waypoint navigation) [waypoints taken relatively]
    ├── test_object_detection.py (same as above i believe but waypoints taken absolutely)
    └── test_takeoff.py (tests take off, fling upwards to 'takeoff' then returning) 
```

Explaining mock mode: instead of having the drone really flying, it simulates the flying of a drone by progressively changing location values in a certain direction, so that some movement scripts can be tested without having the drone actually flying

Flight limitations:
Voltage sag - the sag of the batteries cause the drone to fail safe prematurely, making the flight time much shorter than would be ideal. 
Physical drone component positioning - some components are hard to easily place into position, or have too long or too short of wires for their current position, examples include (as of 3/25/2025):
- WiFi module positioned underneath Battery container, the wire is stretched to brink, and makes positioning when I require to disconnect batteries/replace them more complicated
- The USB cable for the Jetson to the Orin micro usb connection is a much larger usb cable than required, adding unnecessary weight from the cable to one side of the drone
- Battery compartment does not have a easy way to connect a battery, as they are larger now, the Velcro straps no longer properly wrap around the battery, current solution has been using adjustable zip ties, double batteries would cause worse issues as they would be longer


Flight capabilities (what has currently been capable with the python scripts available):
Waypoint navigation works with setting positions found from Mission Planner, copying and writing them into the script/config allows the drone to fly between those waypoints accurately as if they were positioned through the Mission Planner software it self. 
during flight the object detection is accurately running and it has been able to track the correct bullseye pattern and has repositioned to attempt to land on the bullseye location, however the repositioning hasn't been accuratly tuned and may be slightly off, improvements are needed there.

Work needed:
Servo componenets to the drone to hold the payload, and incorporating code into flight code so that payload is dropped accurately after bullseye recognition and repositioning
Repositioning improvements, possibly making it attempt to land at location rather than hover
Implementation additional added challenges including the tarp recognition and whatever we are doing with the balls.

How object detection has been implemented:
Using YOLOv8 and roboflow-
roboflow used to create a dataset, defining the classes and the positioning of the class objects providing video input, each video frame needed to be passed into roboflow and define boundaries of the potential classes of differnet kids of bullseyes and making sure the correct bullseye is search able
yolov8 was used after the dataset was created in order to train the model with the dataset (didnt want to use roboflow for that), yolov8 trained model using dataset on personal computer with enough power, and then can be used with the yolov8 library to look for a specific class from camera frames during flight, if the specific class is found in one of the frames, a condition is changed that would require the drone to reposition and attmept to land at the specific location found at the frame where the bullseye was located

