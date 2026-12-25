# 🤖 3D Mobile Robot Localization Using Particle Filter

## 📌 Project Overview

This project focuses on developing an interactive 3D Mobile Robot Localization simulation using Python and Particle Filter (Monte Carlo Localization).

The main objective is to demonstrate how a mobile robot estimates and tracks its position in a 3D environment despite uncertainties in movement and sensor measurements.

The simulation uses multiple particles to represent possible robot positions. Through prediction, measurement updates, and resampling, the system improves the estimated robot position over time.

## 🎯 Project Objectives

- Simulate mobile robot movement in a 3D environment.
- Implement Particle Filter for robot localization.
- Estimate the robot's position using probabilistic techniques.
- Visualize particle distribution and localization updates.
- Compare actual and estimated robot trajectories.
- Analyze localization accuracy through graphs.
- Provide an interactive 3D visualization of the localization process.

## 🛠️ Technologies Used

- Python
- NumPy
- Matplotlib
- Particle Filter
- Monte Carlo Localization
- 3D Visualization

## 🧠 Methodology

The Particle Filter localization process consists of the following steps:

1. **Particle Initialization:** Generate multiple particles representing possible robot positions.
2. **Prediction:** Update particle positions based on the robot's movement.
3. **Measurement Update:** Compare predicted sensor measurements with actual sensor observations.
4. **Weight Calculation:** Assign weights to particles based on measurement accuracy.
5. **Resampling:** Select particles with higher weights to improve localization.
6. **Position Estimation:** Calculate the estimated robot position using the particle distribution.

## 🏗️ System Architecture

The system follows a probabilistic localization pipeline:

Environment Setup → Robot Motion → Particle Initialization → Prediction → Measurement Update → Weight Calculation → Resampling → Position Estimation → Visualization.

## 🌐 3D Simulation

The interactive 3D visualization demonstrates robot movement and particle distribution in a three-dimensional environment.

**3D Simulation Preview:**

<!-- Add your 3D screenshot here -->

## 📊 Results and Visualizations

The project includes visualizations to understand and evaluate the localization process.

### 1. Actual vs Estimated Trajectory
Compares the robot's actual movement with its estimated trajectory.

### 2. Particle Distribution
Displays the distribution of particles representing possible robot positions.

### 3. Localization Error
Shows the difference between actual and estimated robot positions.

### 4. Interactive 3D Environment
Provides a three-dimensional view of robot movement and localization.

## 📂 Project Structure

```text
3D-Mobile-Robot-Localization/
│
├── main.py
├── requirements.txt
├── README.md
│
├── outputs/
│   ├── 3d_robot_simulation.png
│   ├── particle_distribution.png
│   ├── trajectory_com
