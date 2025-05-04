# Work Report – May 5, 2025

## Tasks

### 1. GoPiGo3 Package Installation on Ubuntu 24.04
- Installed the `gopigo3` package (version 1.1.1) on Ubuntu 24.04.
- Attempted to control motors using a `test.py` script.
- Error indicated the issue was not with the library, but an **incompatibility between the GoPiGo3 board's firmware and the Python library version**.

### 2. Hardware Evaluation
- Considered replacing the Raspberry Pi 5 with an older model.
- Decision: not replaced, as the project will use object detection, SLAM, and LiDAR, which require higher performance than older models can provide.

### 3. Robot Chassis Selection
- Final robot chassis selected: **Maverick Strada MT**  
  [https://www.hpiracing.com/en/kit/mv12615](https://www.hpiracing.com/en/kit/mv12615)

### 4. Hardware Platform Change
New setup:
- Raspberry Pi 5
- Arduino Mega
- L298N Motor Driver

Reasons for change:
- Full control over PWM motor timing
- L298N supports brushed motors directly
- Arduino Mega/Uno R4 has sufficient I/O for motors, sensors, and encoders
- Easy communication with Raspberry Pi 5 via USB or UART

### 5. Prototype Construction
- Rebuilt prototype using parts from PW2
- Added chassis components from GoPiGo kit
- Connected LiDAR and AI Raspberry Pi camera to Raspberry Pi 5

### 6. Communication Setup
- ROS 2 network established between Raspberry Pi 5 and a laptop
- LiDAR runs on Raspberry Pi 5, visualized on laptop using RViz2 and LaserScan plugin

### 7. Minibot Software Testing
- Ran `robot.launch.py` from the `minibot` repository, replacing `sllidar` with `rplidar`
- Observed issues:
  1. LiDAR rotation too slow
  2. No data received on `/scan` topic
  3. LiDAR continued spinning after shutdown
  4. Manual power-off required; port became blocked and required reboot

### 8. Camera Integration Challenges
- AI Raspberry Pi camera not supported on Ubuntu 24.04
- `libcamera-apps` not available in official ARM64 repositories

#### Alternatives Tested

| Alternative | Goal | Result | Status |
|-------------|------|--------|--------|
| Compile `libcamera` manually | Access camera API without apps | Successful | Working |
| Flatpak `libcamera-apps` | Use `libcamera-hello` | Not available | Not available |
| `apt` package | Install via package manager | Not found in repo | Not available |
| `qcam` tool | GUI preview for libcamera | Not in repo | Not available |
| CLI tool `cam` | Capture images | Works with env fix | Working |
| ROS2 `v4l2_camera` | Use camera in ROS 2 | Not possible (missing `/dev/video0`) | Blocked |
| `v4l2loopback` + libcamera bridge | Create fake `/dev/video0` | Not implemented yet | Theoretical |
| Switch to Raspberry Pi OS (Bookworm) | Native camera support | Works | Working |

- No complete camera integration into ROS 2 on Ubuntu 24.04 yet.

## Next Steps

1. Get `minibot` script working with RPLIDAR and display scan data in RViz2
2. Enable motor control using the `minibot` framework
3. Integrate the AI camera

## Suggested Solution

- Create a **Docker container** running **ROS 2** on **Raspberry Pi OS (Bookworm)** to enable full camera support with better compatibility

## Notes

- The `minibot` codebase needs further adjustment to support the new hardware configuration.
