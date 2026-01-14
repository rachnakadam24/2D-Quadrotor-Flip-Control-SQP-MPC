# Robust 2-D Quadrotor Flip via Trajectory Optimization (SQP) and MPC

## 🚀 Project Overview
[cite_start]This project implements a two-layer control framework to enable a planar quadrotor to perform a robust, full $2\pi$ flip maneuver while remaining stable under external disturbances[cite: 681].

The approach consists of two main stages:
1.  [cite_start]**Offline Trajectory Optimization:** Using Sequential Quadratic Programming (SQP) to generate a dynamically feasible reference trajectory that respects actuator limits and altitude ceilings[cite: 682].
2.  [cite_start]**Online Model Predictive Control (MPC):** A real-time tracker that uses a receding horizon to track the reference and reject random external disturbances[cite: 683].

## 🎥 Key Features
* [cite_start]**Nonlinear Dynamics:** Models full 2-D quadrotor dynamics including gravity and inertia[cite: 688].
* [cite_start]**Custom SQP Solver:** Implements a custom Sequential Quadratic Programming solver with a filter line-search method for convergence[cite: 814, 828].
* **Constrained Optimization:** Enforces physical constraints:
    * [cite_start]**Actuator Limits:** $0.0 \le u \le 10.0$ (Thrust cannot be negative or exceed motor capacity)[cite: 759, 761].
    * [cite_start]**Safety Ceiling:** Maximum altitude $p_y^{max} = 3.5m$ to ensure the flip occurs within a safe workspace[cite: 760, 767].
* [cite_start]**Disturbance Rejection:** The MPC continually re-plans (20-step horizon) to correct deviations caused by random external forces[cite: 957, 976].

## 🛠️ Methodology

### 1. System Model
The quadrotor is modeled with 6 state variables and 2 control inputs:
* [cite_start]**State ($x$):** $[p_x, v_x, p_y, v_y, \theta, \omega]^T$ (Position, Velocity, Angle, Angular Rate)[cite: 686].
* [cite_start]**Input ($u$):** $[u_1, u_2]^T$ (Left and Right Motor Thrusts)[cite: 687].

[cite_start]The dynamics are discretized using the Forward Euler method[cite: 699].

### 2. Part 1: Trajectory Optimization (SQP)
[cite_start]We solve a constrained optimization problem to find a nominal trajectory that takes the quadrotor from a hover state to a full flip ($\theta = 2\pi$)[cite: 682].
* [cite_start]**Algorithm:** SQP with QP subproblems solved via `cvxopt`/`qpsolvers`[cite: 810].
* [cite_start]**Cost Function:** Penalizes deviations from the target state and excessive control effort using quadratic weights ($Q, Q_f, R$)[cite: 727].
* [cite_start]**Result:** A smooth reference trajectory (approx. 4 seconds) where altitude peaks at ~3.4m, respecting the 3.5m limit[cite: 857, 890].

### 3. Part 2: MPC Tracking
An online MPC controller tracks the generated reference:
* [cite_start]**Horizon:** $N_{mpc} = 20$ steps (0.8s lookahead)[cite: 957].
* [cite_start]**Frequency:** Real-time capable solve times ($< 0.04s$)[cite: 958].
* [cite_start]**Robustness:** Uses a strong terminal cost $Q_f$ to ensure the system returns to the nominal path after disturbances[cite: 938, 946].

## 📊 Results

### Reference Generation
The SQP solver successfully generates a feasible flip trajectory. [cite_start]The vertical motion peaks smoothly near 3.4m, confirming constraint satisfaction[cite: 890].

### Disturbance Rejection
Under random external disturbances applied every 1 second:
* [cite_start]**Position:** The controller stabilizes altitude deviations and prevents crashes[cite: 963].
* [cite_start]**Attitude:** The quadrotor completes the full $6.28$ rad rotation despite perturbations[cite: 967].
* [cite_start]**Control:** Thrust inputs remain strictly within the $[0, 10]$ bound while reacting rapidly to stabilize the drone[cite: 972].

## ⚙️ Parameters

| Parameter | Value | Description |
| :--- | :--- | :--- |
| **Time Step ($\Delta t$)** | 0.04s | [cite_start]Discretization step [cite: 958] |
| **Horizon ($N_{ref}$)** | 100 | [cite_start]Reference trajectory length [cite: 857] |
| **Horizon ($N_{mpc}$)** | 20 | [cite_start]MPC prediction horizon [cite: 957] |
| **Max Thrust ($u_{max}$)** | 10.0 | [cite_start]Motor saturation limit [cite: 759] |
| **Max Altitude ($p_y^{max}$)**| 3.5m | [cite_start]Vertical ceiling constraint [cite: 760] |

## 💻 Tech Stack
* **Language:** Python
* **Optimization:** `cvxopt` or `qpsolvers` for solving QP subproblems.
* **Simulation:** Custom 2D quadrotor environment.
