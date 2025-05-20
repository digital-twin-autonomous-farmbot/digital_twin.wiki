# Arduino Motor Control Reconfiguration and ROS 2 Integration


## Today the following topics were worked on:

### 1. Arduino Motor Driver Reconfiguration
The Arduino firmware was restructured to move from controlling two DC drive motors to a setup using a single drive motor and one steering servo motor.

**Initial configuration:**

* The original firmware controlled two DC motors using PWM signals and direction pins.

* Each motor accepted linear speed commands independently.

**Current configuration:**

* The system now uses one DC motor for drive and one servo motor for steering.

* For the DC drive motor:

> One digital pin controls forward direction.

> Another digital pin controls reverse direction.

> The ENA pin is connected via a jumper to 5V, providing constant full-speed PWM.

> No dynamic speed control is applied; the motor runs at fixed power when active. This is a workaround and will need further optimization to support variable speed.

### 2. Steering Motor (Servo) Integration
A new steering system was implemented using a servo motor. For this:

* servos.h and servos.ino were created and integrated into the firmware.

* The servo responds to angular commands using the S serial command interface.

### 3. Serial Command Testing via screen
Both motors are now controllable via serial interface using the screen tool. Commands are sent manually to the Arduino through USB serial:

* M<value> to control the drive motor (e.g., M100, M-100, M0)

* S<value> to set the servo steering angle (e.g., S120, S90)

Commands must be sent sequentially. The Arduino interprets each line individually, as designed in ROSArduinoBridge.ino.

### 4. ROS 2 Integration Status
Integration with ROS 2 via the /cmd_vel topic is not yet functional. Although the ROSArduinoBridge.ino firmware is running on the Arduino, and the hardware responds correctly to direct serial commands, messages from ROS 2 are not yet reaching or being interpreted by the Arduino.

### Next steps for ROS 2 integration:

* Establish communication either via rosserial or a custom serial node as used in the minibot project (which relies on a non-rosserial-based bridge).

* Confirm the active serial port and baud rate settings match between ROS 2 and Arduino.

* Ensure the ROS 2 node properly formats and sends commands (M..., S...) via serial.

### Outstanding Issues:

* Motor speed control is currently hardcoded at full speed (due to the ENA jumper). PWM-based speed modulation needs to be re-enabled for full motion control.

* ROS 2 /cmd_vel communication is pending implementation.

* Command queuing or combined M + S message handling on the Arduino may be considered to improve responsiveness.