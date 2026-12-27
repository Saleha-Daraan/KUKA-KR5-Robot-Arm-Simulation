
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

## Simulation Results

The simulation results illustrate the response of the six robot joints and the end-effector position and orientation under joint-space and Cartesian-space motion.

### Joint-Space Simulation

| Joint Response | Position and Orientation |
|---|---|
| ![Joint Response](./KUKA-KR5-Robot-Arm-Simulation/Documents/Plots/Joints_JointSpace.png) | ![Position and Orientation](./KUKA-KR5-Robot-Arm-Simulation/Documents/Plots/JointSpace_Pos_Orien.png) |

### Cartesian-Space Simulation

| Joint Response | Position and Orientation |
|---|---|
| ![Joint Response](./KUKA-KR5-Robot-Arm-Simulation/Documents/Plots/Joints_WorkSpace.png) | ![Position and Orientation](./KUKA-KR5-Robot-Arm-Simulation/Documents/Plots/WorkSpace_Pos_Orien.png) |

### Results Overview

- Joints 2, 3, and 5 exhibit the main motion during the presented simulations.
- Joints 1, 4, and 6 remain at or near zero.
- The end-effector position changes primarily along the X and Z axes.
- The plots illustrate the transient and steady-state responses of the simulated robot.

## Simulation Video

[View Workspace Simulation](./KUKA-KR5-Robot-Arm-Simulation/Documents/Videos/WorkSpace.mp4)

## Project Report

[View Full Project Report (PDF)](./KUKA-KR5-Robot-Arm-Simulation/KR5.pdf)

## Installation & Usage

### Prerequisites

- MATLAB
- Simulink
- Simscape
- Simscape Multibody
- Robotics System Toolbox

### 1. Clone the Repository

```bash
git clone https://github.com/Saleha-Daraan/KUKA-KR5-Robot-Arm-Simulation.git
```

### 2. Open the Project

Launch MATLAB and set the Current Folder to the inner `KUKA-KR5-Robot-Arm-Simulation` directory containing the MATLAB and Simulink files.

Keep the original folder structure to preserve the robot model and mesh file references.

### 3. MATLAB Live Script

Open the project live script:

```matlab
open('KR5.mlx')
```

Review the script and its initialization requirements before execution.

### 4. Joint-Space Simulation

Open the joint-space simulation model:

```matlab
open_system('JointSpace.slx')
```

### 5. Cartesian-Space Simulation

Open the workspace simulation model:

```matlab
open_system('WorkSpace.slx')
```

### 6. Additional Simulink Models

| File | Description |
|---|---|
| `Kinematics.slx` | Robot kinematics model |
| `Real_Model.slx` | Robot simulation model |
| `Trial_version.slx` | Trial simulation model |
| `kr5sixx_r650wp_description.slx` | Robot description model |

Review the model parameters, required workspace variables, and dependencies before running the simulations.

**Note:** This project was developed in 2024. The original MATLAB release and full execution requirements have not been verified. Compatibility may vary across MATLAB versions.
