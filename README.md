
# KUKA KR5 Robot Arm Simulation

Modeling, kinematics, and simulation of a 6-axis KUKA KR5 robotic arm using MATLAB, Simulink, and Simscape Multibody, with joint-space and Cartesian-space motion control.

![MATLAB](https://img.shields.io/badge/MATLAB-E16737?style=flat-square)
![Simulink](https://img.shields.io/badge/Simulink-397DE0?style=flat-square)
![Simscape Multibody](https://img.shields.io/badge/Simscape_Multibody-7454C6?style=flat-square)
![URDF](https://img.shields.io/badge/URDF-00B8A9?style=flat-square)
![Robotics](https://img.shields.io/badge/Robotics-22314E?style=flat-square)
![Developed](https://img.shields.io/badge/Developed-2024-7454C6?style=flat-square)

## Project Objectives

- Model and simulate a six-axis industrial robotic arm.
- Analyze robot kinematics and dynamics.
- Import the robot structure from a URDF file into MATLAB.
- Apply decentralized control to individual robot joints.
- Explore joint-space and Cartesian-space motion.
- Investigate the robot's workspace and range of motion.

## Methodology

### 1. Robot Modeling

Import the KUKA KR5 robot model from a URDF file using MATLAB's `importrobot` function and represent its links and joints as a `rigidBodyTree` object.

### 2. Kinematic Analysis

Use the robot's kinematic model to study joint configurations and Cartesian-space motion.

### 3. Dynamic Simulation

Use Simscape Multibody to simulate the physical behavior and dynamics of the robotic arm.

### 4. Decentralized Joint Control

Control each robot joint individually using a decentralized control approach.

### 5. Motion and Workspace Analysis

Explore robot motion in joint space and Cartesian space to study its configurations, workspace, and range of motion.
