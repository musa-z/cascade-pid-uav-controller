# Cascade PID UAV Controller

Python-based cascade PID control project for UAV position and yaw stabilisation. The controller tracks position and yaw targets by converting global position errors into velocity and yaw-rate commands, then evaluates the response in simulation and on a real DJI Tello drone.

## Overview

This project implements and tests a cascade PID controller for UAV trajectory tracking.

The controller stabilises the UAV in X, Y, Z and yaw while following step changes in target position. It was tested in both simulation and real-world flight conditions to compare ideal controller behaviour against practical hardware limitations such as delay, overshoot, noise and slower response.

The project focuses on control design, coordinate-frame transformations, dynamic response analysis and simulation-to-real performance comparison.

## Project Media

### Simulation Controller Response

![Simulation controller response](media/simulation-results.png)

### Real-World Controller Response

![Real-world controller response](media/real-results.png)

### Real-World Flight Demo

![Real-world flight demo](media/flight-demo.gif)

### Simulation Flight Demo

![Simulation flight demo](media/simulation-flight.gif)

## Key Features

- Designed a cascade PID controller for UAV position and yaw stabilisation
- Converted position and yaw errors into velocity and yaw-rate control commands
- Applied coordinate-frame transformations between global position error and body-frame control inputs
- Tested step-response behaviour for X, Y, Z and yaw targets
- Compared simulation performance against real-world DJI Tello flight results
- Analysed rise time, overshoot, steady-state error and total position error
- Evaluated simulation-to-real differences caused by hardware limits, delay and measurement noise

## Technologies Used

- Python
- NumPy
- Matplotlib
- PID control
- Cascade control
- Coordinate-frame transformations
- UAV dynamics
- DJI Tello drone testing
- Simulation testing
- Data analysis

## Repository Structure

    cascade-pid-uav-controller/
    ├── code/
    ├── media/
    │   ├── simulation-results.png
    │   ├── real-results.png
    │   ├── flight-demo.gif
    │   └── simulation-flight.gif
    ├── README.md
    ├── requirements.txt
    └── LICENSE

## Control Pipeline

    Target Position and Yaw
             ↓
    Position / Yaw Error Calculation
             ↓
    Cascade PID Controller
             ↓
    Coordinate-Frame Transformation
             ↓
    Velocity and Yaw-Rate Commands
             ↓
    UAV Response
             ↓
    Error Analysis and Performance Metrics

## Control Method

The controller uses a cascade PID structure to track X, Y, Z and yaw targets. Position errors are calculated in the global frame and transformed into velocity and yaw-rate commands suitable for the UAV.

The controller output is evaluated by comparing target trajectories against measured UAV position and yaw response. This allows the behaviour of the controller to be analysed in terms of response speed, overshoot, steady-state error and total tracking error.

## Simulation Testing

Simulation testing was used to evaluate the controller under controlled conditions.

The simulated response shows faster convergence, smoother tracking and lower steady-state error compared with real-world flight. This provided a baseline for assessing the controller design before physical testing.

## Real-World Testing

The controller was tested on a DJI Tello drone to compare simulation behaviour with real hardware performance.

The real-world response showed larger overshoot, slower convergence and higher tracking error compared with simulation. This highlights practical simulation-to-real effects such as latency, sensor noise, actuator limits, aerodynamic disturbance and less precise onboard state estimation.

## Results Summary

Simulation results showed stable target tracking with low steady-state error after each step input.

Real-world testing showed the same general control behaviour but with reduced precision and more oscillation. The comparison demonstrates why physical validation is important when developing UAV control systems.

## Setup

Clone the repository:

    git clone https://github.com/musa-z/cascade-pid-uav-controller.git
    cd cascade-pid-uav-controller

Install dependencies:

    pip install -r requirements.txt

Run the project scripts from the code folder:

    cd code

## Limitations and Future Improvements

Performance depends on controller tuning, sensor quality, state-estimation accuracy, actuator limits, communication delay and environmental conditions.

Future improvements would include retuning the controller specifically for real-world flight, adding filtering to reduce measurement noise, improving state estimation, testing smoother trajectories instead of step inputs, adding automatic gain tuning and comparing the cascade PID controller against model predictive control.
