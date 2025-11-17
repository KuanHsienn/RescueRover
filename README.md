# CG2111 Alex Robot Project

A robotics project featuring Alex, an Arduino-based autonomous robot with color sensing, obstacle detection, and secure TLS communication capabilities.

## Overview

Alex is a wheeled robot designed for autonomous navigation with the following capabilities:
- **Movement Control**: Forward, backward, and turning with encoder-based distance tracking
- **Color Detection**: TCS230/TCS3200 RGB color sensor to identify objects (white, red, green)
- **Obstacle Avoidance**: Ultrasonic sensor (HC-SR04) for distance measurement
- **Audio Feedback**: MP3 module for audio announcements
- **Secure Communication**: TLS-encrypted client-server architecture for remote control
- **ROS Integration**: RPLidar support for advanced mapping and navigation

## Project Structure

```
├── Alex/                    # Original Arduino firmware (non-OOP)
├── Alex_oop/               # Refactored Arduino firmware (OOP design)
│   └── Alex/              # Main Arduino code with modular sensor classes
├── TLS_client/            # TLS client for remote control (laptop/desktop)
├── TLS_server/            # TLS server running on Raspberry Pi
├── src/                   # ROS workspace
│   └── rplidar_ros/      # RPLidar ROS package
├── Setup files/           # Installation scripts
├── mp3_files/             # Audio files for feedback
└── README.md              # This file
```

## Hardware Components

### Arduino (Main Controller)
- Arduino Mega 2560
- TCS230/TCS3200 Color Sensor
- HC-SR04 Ultrasonic Sensor
- Wheel Encoders (4 ticks per revolution)
- DC Motors with motor driver
- MP3 player module
- RGB LED indicators

### Raspberry Pi (Communication Hub)
- Manages TLS communication
- Interfaces with Arduino via serial (UART)
- Hosts TLS server for client connections
- Optional: RPLidar support

## Features

### 1. Arduino Firmware

#### Basic Version (`Alex/`)
- Monolithic architecture
- All sensor logic in main file
- Suitable for understanding the full system

#### Object-Oriented Version (`Alex_oop/`)
- Modular design with separate classes:
  - `color_sensor.cpp/h`: Color detection logic
  - `ultrasonic_sensor.cpp/h`: Distance measurement
  - `led.cpp/h`: LED control
  - `mp3.cpp/h`: Audio playback
- Easier to maintain and extend

### 2. Communication Protocol

The project uses a custom packet-based protocol:
- **Command Packets**: Movement commands (forward, reverse, turn)
- **Status Packets**: Robot state (encoder ticks, color, distance)
- **Error Packets**: Error reporting
- **Message Packets**: Text messages

### 3. TLS Secure Communication

- **TLS Client** (`TLS_client/`): Run on laptop for remote control
  - SDL2 integration for keyboard input
  - Real-time status monitoring
  
- **TLS Server** (`TLS_server/`): Run on Raspberry Pi
  - Bridges network and Arduino serial communication
  - Certificate-based authentication

### 4. Color Detection

Calibrated for:
- **White objects**: Background/neutral items
- **Red victims**: Emergency/target items
- **Green victims**: Safe/friendly items

Audio feedback announces detected colors.

### 5. ROS Integration

RPLidar support for:
- 2D SLAM mapping
- Obstacle detection
- Path planning

## Setup Instructions

### Arduino Setup

1. Install required libraries:
   - Serialization library (included in project)
   
2. Upload firmware:
   ```bash
   # For OOP version (recommended)
   # Open Alex_oop/Alex/Alex.ino in Arduino IDE and upload
   ```

3. Configure hardware pins as per the code:
   - Color sensor: Pins 31-34, 41
   - Ultrasonic: Pins 20-21
   - LEDs: Pins 44-46

### Raspberry Pi Setup

1. Run setup scripts:
   ```bash
   cd "Setup files"
   ./setup.sh
   ```

2. Generate TLS certificates:
   ```bash
   # Follow TLS documentation to create:
   # - alex.key (server private key)
   # - alex.crt (server certificate)
   # - signing.pem (CA certificate)
   ```

3. Build and run TLS server:
   ```bash
   cd TLS_server
   # Compile (requires OpenSSL)
   g++ tls-alex-server.cpp make_tls_server.cpp tls_server_lib.cpp \
       tls_pthread.cpp tls_common_lib.cpp serial.cpp serialize.cpp \
       -pthread -lssl -lcrypto -o tls-alex-server2
   
   # Run server
   ./tls-alex-server2
   ```

### Client Setup

1. Build TLS client:
   ```bash
   cd TLS_client
   # Requires SDL2 and OpenSSL
   g++ tls-alex-client-sdl.cpp make_tls_client.cpp tls_client_lib.cpp \
       tls_pthread.cpp tls_common_lib.cpp -pthread -lssl -lcrypto \
       -lSDL2 -o tls-alex-client-final
   ```

2. Run client:
   ```bash
   ./tls-alex-client-final
   ```

3. Control commands:
   - `W`: Forward
   - `S`: Backward  
   - `A`: Turn left
   - `D`: Turn right
   - `E`: Stop
   - `C`: Get status
   - `P`: Clear statistics
   - `Q`: Quit

### ROS Setup (Optional)

```bash
cd src
catkin_make
source devel/setup.bash
roslaunch rplidar_ros rplidar.launch
```

## Configuration

### Robot Dimensions
- Length: 25.8 cm
- Breadth: 16.0 cm
- Wheel circumference: 22 cm
- Diagonal: 30.35 cm

### Serial Communication
- Port: `/dev/ttyACM0`
- Baud rate: 9600
- Update `PORT_NAME` in code if different

### Color Sensor Calibration
Adjust in Arduino code based on your sensor:
```cpp
unsigned long redMin = 460;
unsigned long redMax = 890;
// ... similar for green and blue
```

## Notes

- Ensure all file paths in setup scripts are updated for your environment
- The original README mentioned "we are noobs" - this project shows great learning!
- TLS certificates must be properly configured for secure communication
- Test color sensor calibration in your lighting conditions

## Course Information

Project for: **CG2111 - Engineering Principles and Practice II**  
Team: **B03-6B**

## Future Improvements

- Add autonomous navigation algorithms
- Implement SLAM with RPLidar
- Enhanced obstacle avoidance logic
- Web-based control interface
- Battery monitoring system

## Troubleshooting

**Arduino not responding:**
- Check serial port connection
- Verify baud rate matches
- Wait 2 seconds after connection for Arduino reboot

**TLS connection fails:**
- Verify certificates are in correct directories
- Check server is running on correct port (5001)
- Ensure firewall allows connection

**Color sensor inaccurate:**
- Recalibrate using calibration sketch
- Ensure consistent distance (10-13 cm)
- Check lighting conditions

## License

Educational project for NUS CG2111 course.

