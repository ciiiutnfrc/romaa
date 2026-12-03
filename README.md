# RoMAA, an open source differential drive mobile robot

The desing and integration of the RoMAA (in accordance with its name in Spanish) robot arises from the necessity to have a vehicle suitable for carrying out different experiments in the robotics research field.

In terms of general design, the robot needed to be compact enough for use in indoor environments, such as offices, homes, or laboratories. At the same time, its size had to accommodate the mounting of various sensors (e.g., sonar or laser scanners) and actuators (e.g., pan-and-tilt units or robotic manipulators). Furthermore, a key priority was the use of components that are readily available on the local market, involve low machining costs, and require minimal maintenance.

Given these design requirements, a differential-drive architecture was chosen. This configuration offers high maneuverability in confined spaces and utilizes a minimal number of moving mechanical parts, which in turn reduces maintenance needs. An additional advantage of a differential-drive system is that it simplifies both the control of the robot and the generation of its movement trajectories.

A fundamental requirement for the design of the entire system—including the hardware, firmware, and software of the onboard PC—is that it remain open, so as to allow the researcher using the platform to access any stage of the system.

More information about the RoMAA robot can be found at the following [link](https://ciii.frc.utn.edu.ar/wiki/Robotica/RoMAARobot) (in spanish).

## Components

- Remsi 551202 motors (60W, 2000 rpm).
- Autonics E40HB10-1000 encoders (1000 pulses per revolution).
- Probattery BSLA-12260-CPM battery (12V, 26Ah).

## Dimensions

- Width: 520 mm, Length: 570 mm, Height: 200 mm.
- Wheel diameter: 45 mm.
- Distance between wheels: 455 mm.
- Minimum turning radius: 0 mm.
- Minimum space required for turning: 410 mm.
- Approximate weight: 30 kg.

## Related repositories

- [`romaa_cad`](https://github.com/ciiiutnfrc/romaa_cad): RoMAA robot drawing with FreeCAD.
- [`romaa_comm`](https://github.com/ciiiutnfrc/romaa_comm): Communication library for the RoMAA robot.
- [`romaa_driver`](https://github.com/ciiiutnfrc/romaa_driver): ROS driver for the RoMAA mobile robot.
- [`romaa_ros`](https://github.com/ciiiutnfrc/romaa_ros): ROS packages for the RoMAA robot.
- [`ddrc_esp32`](https://github.com/ciiiutnfrc/ddrc_esp32): Differential drive robot controller based on ESP32.
- [`romaa_driver_ros2`](https://github.com/ciiiutnfrc/romaa_driver_ros2):  ROS 2 driver for the RoMAA mobile robot .
- [`romaa_driver_interfaces`](https://github.com/ciiiutnfrc/romaa_driver_interfaces): Interface definition for RoMAA robot driver node.
