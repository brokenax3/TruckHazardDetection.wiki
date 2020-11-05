Welcome to the TruckHazardDetection wiki!

# Overview

This is the product documentation for Truck Hazard Detection System created by XIV Consulting. It is a modular system which provides additional safety features for older trucks.

The code for the project resides at [TruckHazardDetection](https://github.com/brokenax3/TruckHazardDetection). Bug reports and suggestions are welcome.

# Features
- Auto-start
- Loading and Saving Configuration on Boot
- Automatic Camera Switching
- Distance Detection
- Easy Configuration with User Interface

# Quick Start
1. Input desired Camera Stream URL according to the instructions provided in the Settings Tab.
2. Select the Camera that was set up and tick the camera in the Activation Box.
3. Apply and Save the configured settings and return to the Video Stream Tab.

# Configuration

## Camera Stream
The Main Processing Unit supports 3rd party cameras which utilise the Real Time Streaming Protocol. Evidently, this should be done over WiFi. As an example, the [Droid Cam](https://play.google.com/store/apps/details?id=com.dev47apps.droidcam&hl=en&gl=US) Android Application can be configured to be used with the system.

The camera stream input URL text box corresponds to the label shown. The IP Address should be input as follows:

> http://10.0.0.74:4747/video

The URL field also accepts inputs from RTSP streams as long as the video sent is encoded with H264 encoding and has a valid video file.

The configuration file can be found in "thazard.conf".

The syntax of the configuration file is as follows:

```bash
1\left\http://10.0.0.74:4747/video
2\right\"gst-pipeline: videotestsrc"
3\leftToggle\2
4\rightToggle\2
```

As of 05-11-2020, the Truck Hazard Detection System only supports two camera streams and future software updates is planned for multi-camera support.

## Distance Detection
Distance detection with the Ultrasonic Sonic Sensor Module is done over WiFi. Hence, the Ultrasonic Sensor Module needs to be connected to the Main Processing Unit. 

The distance measured and collected can be found in "distanceLeft.txt" for the left Ultrasonic Sensor Module and "distanceRight.txt" for the right Ultrasonic Sensor Module.

# F.A.Q
1. Help! My modules are not working!

First, ensure that the hotspot of the Main Processing Unit is configured properly. Next, connect a mouse and keyboard to the system or SSH into the system by connecting to the network. 

If you have plugged in a mouse and keyboard:
- Open a web browser and type in the following IP Address in the URL field `10.3.141.1`. The username is `admin` and the password is `secret`.

If you are trying to connect to the Wi-Fi network for SSH:
- The access point SSID is `raspi-webgui` and the password is `ChangeMe`.

Next, ensure that all the modules are connected to the Main Processing Unit by checking the **Connected Devices** section. The Host name and IP Address should indicate the devices that are connected to the network. If all modules are connected properly, a huge indicator will be a hardware issue. Open an issue on Github with the following logs and the team will get back to you.

> sudo dmesg

> sudo journalctl -b 0 

2. No matter what URL for the camera streams was input, the camera would not show!

Ensure that the camera is connected to the Main Processing Unit as indicated in Question 1. Error Pop-ups should be prompted as soon as the Apply Button was pressed. 

- Invalid Camera. Camera activated but not given an address.
    - The checkbox for the camera was activated but no URL was provided to the corresponding field
- Invalid Configuration File. Check configuration file for the correct syntax.
    - The configuration file might be corrupted. Overwrite the configuration file by assigning new settings and pressing Save.

# Reporting a Bug
 Open an issue on Github with the following logs and the team will get back to you.

> sudo dmesg

> sudo journalctl -b 0 

# Changelog
- Version 1.0.0 (5-11-2020)
    - Added detailed troubleshooting instructions.

# Acknowledgements
This is a project for ECTE350 by Team 14 - XIV Consulting in University of Wollongong.
