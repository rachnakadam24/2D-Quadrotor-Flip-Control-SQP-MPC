# Robust 2-D Quadrotor Flip via Trajectory Optimization (SQP) and MPC

## 🚀 Project Overview

This project implements a robust two-layer control framework for a planar (2-D) quadrotor to perform an acrobatic **looping (flip) maneuver** while maintaining stability under random external disturbances.
The approach combines offline **Trajectory Optimization** using a custom **Sequential Quadratic Programming (SQP)** solver with an online **Model Predictive Controller (MPC)** for real-time tracking and disturbance rejection. The entire implementation is provided in a runnable Jupyter Notebook.

## 🎥 Key Features

* **Custom SQP Solver:** Implements a full SQP algorithm from scratch, including:
* Gradient and Hessian computation for the cost function.
* Linearization of nonlinear constraints ().
* **Filter Line Search** to accept steps based on cost reduction or feasibility improvement.


* **Constrained Optimization:** Enforces physical limits:
* **Actuator Limits:**  (Thrust constraints).
* **Dynamic Constraints:** Discretized system dynamics using Euler's method.


* **Robust MPC Tracking:** Uses the optimized trajectory as a reference for a receding horizon controller that re-plans in real-time to reject random perturbations.
* **Simulation & Animation:** Includes a full physics simulator and animation engine using `matplotlib` and `IPython`.

## 🛠️ Methodology

### 1. System Model

The quadrotor is modeled as a 2D rigid body with 6 state variables and 2 control inputs. The dynamics are discretized using **Euler's Method** ().

* 
**State ():**  (Position, Velocity, Orientation, Angular Rate).


* 
**Input ():**  (Left and Right Motor Thrusts).



### 2. Part 1: Trajectory Optimization (Offline)

We generate a nominal reference trajectory that takes the drone from a starting hover to a full loop ().

* 
**Algorithm:** Custom SQP with inner QP solver.


* 
**Cost Function:** Designed to minimize state error and control effort while enforcing the flipping motion.


* 
**Constraints:** Nonlinear dynamics and actuator saturation ().



### 3. Part 2: MPC Tracking (Online)

An online controller tracks the pre-computed reference in the presence of disturbances.

* 
**Disturbance:** The simulator applies random external pushes every 1 second when `disturbance=True`.


* 
**Logic:** Solves a short-horizon optimization problem at each time step to correct deviations.



## ⚙️ Model Parameters (`quadrotor.py`)

| Parameter | Value | Description |
| --- | --- | --- |
| **Mass ()** | 0.450 kg | Quadrotor mass |
| **Inertia ()** | 0.09 kg⋅m² | Moment of inertia |
| **Length ()** | 0.14 m | Distance from center to rotor |
| **Gravity ()** | 9.81 m/s² | Gravity constant |
| **Time Step ()** | 0.04 s | Integration step size |
| **State Dim** | 6 |  |
| **Control Dim** | 2 |  |

## 💻 Tech Stack

* **Language:** Python
* **Environment:** Jupyter Notebook
* **Libraries:** `numpy`, `matplotlib` (for animation), `cvxopt`/`qpsolvers` (for QP subproblems).

## 🚀 Usage

1. **Setup:** Ensure `quadrotor.py` and `project1.ipynb` are in the same directory.
2. **Run Part 1:** Open `project1.ipynb` and run the cells for Part 1 to generate the optimal flipping trajectory.
3. **Run Part 2:** Run the MPC cells to simulate the quadrotor tracking the flip under disturbances.
4. **Visualize:** The notebook automatically generates an HTML5 video of the quadrotor performing the maneuver using `quadrotor.animate_robot`.

## 👏 Acknowledgments
* **Base Simulation Code:** The `quadrotor.py` module, including the dynamics engine and animation utilities, was provided by the course instructor.
* **Controller Implementation:** The SQP solver, MPC logic, and trajectory optimization algorithms in `SQP_MPC_2d_quadrotor_flip.ipynb` were developed by Rachna Kadam.
