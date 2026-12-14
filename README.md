# Teleoperation-Based Control of a Collaborative Robot Using a Haptic Device

**Research Internship | Indian Institute of Technology Madras (IIT Madras)**  
**Programme:** ANRF PAIR Project  
**Supervisor:** Dr. Anuj Kumar Tiwari

---

## 1. Project Overview

This project focuses on teleoperation-based control of a collaborative robot using a Geomagic Touch haptic device.

The objective was to understand the working principles of haptic devices, capture Cartesian position data, analyse motion behaviour through graphical visualization, and study the mapping of haptic input to a Doosan collaborative robot.

The project explores the application of haptic interfaces in human–robot interaction and collaborative robotic control.

## 2. Objectives

- Understand the working principles of haptic devices.
- Study Cartesian coordinate representation and motion.
- Extract and log position values (X, Y, Z) from the Geomagic Touch device.
- Visualize motion data using 2D graphs and 3D trajectories.
- Study Cartesian pose mapping from the haptic device to a Doosan collaborative robot.

## 3. System Setup and Technologies

### Hardware
- Geomagic Touch Haptic Device
- Doosan Collaborative Robot

### Software and Tools
- OpenHaptics SDK
- C++ Programming Environment
- Python
- Pandas
- Matplotlib

## 4. Understanding Haptic Devices

Haptic devices are electromechanical systems that enable interaction with virtual or remote environments through the sense of touch.

In a teleoperation system:
- The haptic device acts as the master device.
- The robotic manipulator acts as the slave system.
- The operator's movements provide input for robotic motion.

The Geomagic Touch provides six-degree-of-freedom sensing, making it suitable for position and motion analysis.

## 5. Methodology

The project followed these major stages:

1. Studied the structure and kinematics of the Geomagic Touch device.
2. Installed and configured the required software tools.
3. Extracted Cartesian position values (X, Y, Z) from the haptic device.
4. Logged position data sequentially during stylus movement.
5. Processed and visualized the recorded data using Python.
6. Studied Cartesian pose mapping to a Doosan collaborative robot.

### Cartesian Pose Mapping

The Cartesian position obtained from the haptic device represents the stylus position in its own coordinate frame.

For robotic teleoperation, the following steps are required:

- Scaling the haptic device workspace to match the robot workspace.
- Aligning the coordinate frames of the haptic device and robot.
- Transforming the haptic Cartesian pose into a robot-compatible end-effector pose.
- Transmitting the transformed pose to the robot controller.

The mapped Cartesian pose was transmitted to the Doosan collaborative robot, and robot movement was demonstrated based on the received pose commands.

## 6. Implementation and Data Logging

Cartesian position values were recorded while moving the Geomagic Touch stylus.

Each data sample contained:
- X position
- Y position
- Z position

The recorded data was stored in a CSV file named `pose_log.csv`.

Since explicit timestamps were not recorded, the sample index was used to represent the order of data acquisition.

Python scripts were used to process the logged data and generate visualizations for motion analysis.

## 7. Results and Visualization

### 7.1 Geomagic Touch Device

The Geomagic Touch device was used to capture Cartesian position data during stylus movement.

![Geomagic Touch Device](images/geomagic-touch.jpeg)

### 7.2 Doosan Collaborative Robot

The Doosan collaborative robot was used as the robotic system for studying haptic-based teleoperation.

![Doosan Collaborative Robot](images/doosan-robot.jpeg)

### 7.3 Cartesian Position Analysis

The recorded X, Y and Z position values were visualized against the sample index.

**X Position vs Sample Index**

![X Position](images/x-position.jpeg)

**Y Position vs Sample Index**

![Y Position](images/y-position.jpeg)

**Z Position vs Sample Index**

![Z Position](images/z-position.jpeg)

### 7.4 3D Trajectory Visualization

The three-dimensional trajectory represents the spatial movement of the Geomagic Touch stylus using the recorded Cartesian coordinates.

![3D Trajectory](images/3d-trajectory.jpeg)

## 8. Challenges Faced

The major challenges encountered during the internship included:

- Software installation and dependency management.
- Understanding coordinate-frame alignment.
- Data logging and visualization issues.

These challenges were addressed through debugging, experimentation and guidance from teammates.

## 9. Applications

Haptic-based teleoperation has potential applications in:

- Industrial robotic manipulation.
- Human–robot interaction.
- Collaborative robotics.
- Remote robotic operations.
- Haptic-based control systems.

## 10. Future Work

Possible extensions of this work include:

- Implementation of force feedback.
- Analysis of teleoperation stability under different scaling factors.
- Performance evaluation under varying operating conditions.
- Improvement of data logging and visualization for long-duration experiments.

## 11. Conclusion

This research internship provided practical exposure to haptic devices and teleoperation-based robotic control.

The extraction and visualization of Cartesian position data demonstrated motion capture using the Geomagic Touch device. The study and implementation of Cartesian pose mapping to a Doosan collaborative robot provided valuable experience in haptic-based teleoperation and collaborative robotics.

## 12. References

- Geomagic Touch User Manual.
- OpenHaptics Toolkit Documentation.
- Doosan Robotics Technical Documentation.
- Research literature on haptic teleoperation.

---

**Internship Organization:** Indian Institute of Technology Madras  
**Project:** ANRF PAIR Project  
**Supervisor:** Dr. Anuj Kumar Tiwari
