# ESP32-CAM Surveillance Bot

![ESP32-CAM Surveillance Bot](assets/surveillance-bot.jpeg)

## Overview

ESP32-CAM Surveillance Bot is a low-cost IoT-based surveillance car designed for real-time video monitoring and remote movement control over WiFi. The project uses an ESP32-CAM module to capture live video and stream it to a smartphone or computer through a browser-based interface.

This project demonstrates how embedded systems, wireless networking, IoT communication, camera streaming, and motor control can be combined to build a practical surveillance system for homes, restricted areas, industrial spaces, and locations that are difficult to access directly.

## Features

- Real-time video streaming using the ESP32-CAM camera module
- Browser-based control interface over WiFi
- Forward, backward, left, right, and stop movement controls
- LED light ON/OFF control
- MJPEG live stream served from the ESP32-CAM
- Lightweight web server hosted directly on the ESP32
- Suitable for remote monitoring and surveillance applications

## Project Description

The surveillance bot is built around the ESP32-CAM, a compact microcontroller board with an integrated camera and WiFi capability. Once powered and connected to a WiFi network, the bot starts a local web server. Users can open the ESP32-CAM IP address in a browser to view the live camera feed and control the bot movement.

The bot uses GPIO pins to drive the left and right motors through a motor driver circuit. Separate web endpoints are used for movement commands and LED control. The video stream is served on a separate stream port, allowing the camera feed and control page to work together in real time.

## Hardware Components

- ESP32-CAM module, AI Thinker model
- Motor driver module
- DC motors with wheels
- Robot car chassis
- Battery or regulated power supply
- Jumper wires
- LED or onboard flash light
- Smartphone or computer for monitoring

## Software Requirements

- Arduino IDE
- ESP32 board package for Arduino IDE
- WiFi network
- Required ESP32 camera libraries, included with the ESP32 board package

## Code Files

- `ESP32CAM_Car.ino` - main Arduino sketch, WiFi setup, camera configuration, GPIO setup, and server start logic
- `app_httpd.cpp` - HTTP server, video streaming, movement command handlers, LED handlers, and camera control endpoints
- `camera_index.h` - compressed camera web UI asset

## GPIO Pin Configuration

| Function | GPIO Pin |
| --- | --- |
| Left motor backward | GPIO 2 |
| Left motor forward | GPIO 14 |
| Right motor forward | GPIO 15 |
| Right motor backward | GPIO 13 |
| LED / light | GPIO 4 |

## Web Controls

The bot exposes these browser endpoints:

| Endpoint | Action |
| --- | --- |
| `/` | Opens the control page |
| `/go` | Moves the bot forward |
| `/back` | Moves the bot backward |
| `/left` | Turns the bot left |
| `/right` | Turns the bot right |
| `/stop` | Stops all motors |
| `/ledon` | Turns the light on |
| `/ledoff` | Turns the light off |
| `:81/stream` | Opens the live video stream |

## Setup Instructions

1. Open `ESP32CAM_Car.ino` in Arduino IDE.
2. Install the ESP32 board package if it is not already installed.
3. Select an ESP32 board with PSRAM support, such as `AI Thinker ESP32-CAM` or `ESP32 Wrover Module`.
4. Update the WiFi credentials in the sketch:

```cpp
const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";
```

5. Connect the ESP32-CAM to your computer using a suitable USB-to-serial programmer.
6. Upload the code to the ESP32-CAM.
7. Open the Serial Monitor at `115200` baud.
8. After WiFi connects, copy the IP address shown in the Serial Monitor.
9. Open the IP address in a browser to access the surveillance bot control page.

## Working

After booting, the ESP32-CAM initializes the camera, connects to the configured WiFi network, and starts two web servers. The main server handles the control page and movement commands. The stream server provides the live MJPEG camera feed.

When a user presses a movement button in the browser, the page sends an HTTP request to the ESP32-CAM. The corresponding handler changes the GPIO output states, which control the motor driver and move the bot. Releasing the button sends the stop command, stopping the motors.

## Applications

- Home surveillance
- Restricted-area monitoring
- Industrial area inspection
- Remote observation of inaccessible locations
- IoT and embedded systems learning project

## Future Enhancements

- Motion detection
- Real-time alert notifications
- Cloud or local footage storage
- Mobile app control
- Obstacle detection
- Autonomous navigation
- Pan and tilt camera control

## Team Members

- Tanvi Maheshwari - RA2411026010811
- Taneesh Santosh Gaikwad - RA2411026010812
- Aayushmaan Chakraborty - RA2411026010813
- Radhu Krishnan Nair - RA2411026010814
- Shashank Prasad - RA2411026010816
- S Roshan Ibrahim - RA2411026010817
- Sachin K - RA2411026010818
- Dara Abhinav Guptha - RA2411026010819

## Faculty Incharge

Dr. Venkata Ravindra A  
Department of Physics and Nanotechnology  
College of Engineering and Technology  
SRM Institute of Science and Technology, Kattankulathur, Tamil Nadu

## Repository

GitHub: [ESP32-cam-Surveillance-Bot](https://github.com/sachin0610-srm/ESP32-cam-Surveillance-Bot.git)
