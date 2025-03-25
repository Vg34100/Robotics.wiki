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
