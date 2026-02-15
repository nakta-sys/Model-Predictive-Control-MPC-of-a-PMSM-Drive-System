# Model Predictive Control (MPC) of a PMSM Drive System

This repository contains an ongoing project focused on developing a Model Predictive Control (MPC) strategy for a Permanent Magnet Synchronous Motor (PMSM) drive using MATLAB/Simulink.

The objective is to design an advanced predictive controller that achieves high-performance **speed and torque control** while respecting system constraints, making it highly relevant to modern industrial electric drive applications.

---

## Project Motivation

PMSM drives are widely used in:

- Industrial motor drives  
- Robotics and automation  
- Electric vehicles and traction systems  
- High-efficiency electrification solutions  

Traditional approaches such as PI/PID-based Field-Oriented Control (FOC) are effective, but **MPC offers key advantages**, including:

- Constraint-aware control  
- Improved transient response  
- Multi-variable optimization  
- Direct handling of voltage and current limits  

---

## Control Objectives

The MPC controller is designed to:

- Track a desired **speed reference**  
- Regulate **dq-axis stator currents**  
- Optimize torque production efficiently  
- Respect inverter and motor constraints such as:
  - Current limits  
  - Voltage saturation  
  - Torque bounds  

---

## System Overview

### Motor Type
- Permanent Magnet Synchronous Motor (PMSM)

### Modeling Framework
The motor is modeled in the **dq-reference frame**, where:

- \( i_d \) controls flux  
- \( i_q \) controls torque  

### Key Controlled Variables

- Rotor speed \( \omega \)  
- Electromagnetic torque \( T_e \)  
- dq-axis currents \( i_d, i_q \)  

---

## Mathematical Model (dq-frame)

The PMSM electrical dynamics in the synchronous reference frame are given by:

### d-axis voltage equation

$$
v_d = R_s i_d + L_d \frac{di_d}{dt} - \omega_e L_q i_q
$$

### q-axis voltage equation

$$
v_q = R_s i_q + L_q \frac{di_q}{dt} + \omega_e \left( L_d i_d + \lambda_f \right)
$$

Where:

- \(R_s\) : stator resistance  
- \(L_d, L_q\) : dq-axis inductances  
- \(\omega_e\) : electrical angular speed  
- \(\lambda_f\) : permanent magnet flux linkage  

---

## Electromagnetic Torque

The produced electromagnetic torque is:

$$
T_e = \frac{3}{2} p \left( \lambda_f i_q + (L_d - L_q)i_d i_q \right)
$$

Where:

- \(p\) : number of pole pairs  

---

## MPC Formulation

At each control step, MPC solves an optimization problem over a prediction horizon \(N_p\).

A typical quadratic cost function is:

$$
J = \sum_{k=0}^{N_p}
\left[
(\omega_k - \omega_{ref})^2 Q
+ \Delta u_k^2 R
\right]
$$

Where:

- \(\omega_{ref}\) : speed reference  
- \(Q\) : speed tracking weight  
- \(R\) : control smoothness weight  
- \(u\): control input (dq voltages or current commands)  

---

## Constraints

The controller enforces practical operating limits such as:

### Current constraints

$$
|i_d|, |i_q| \leq i_{max}
$$

### Voltage constraints

$$
|v_d|, |v_q| \leq v_{max}
$$

These ensure safe inverter and motor operation.

---

## Repository Structure *(Planned)*

| File/Folder | Description |
|------------|-------------|
| `pmsm_mpc_model.slx` | Main Simulink model of PMSM drive with MPC controller |
| `mpc_setup.m` | MPC controller initialization and tuning parameters |
| `pmsm_parameters.m` | Motor and inverter parameter definitions |
| `reference_signals.mat` | Speed or torque reference trajectories |
| `docs/` | Notes, derivations, and future documentation |

---

## Current Progress

- [x] PMSM dynamic model setup in dq-frame  
- [x] Initial speed control structure in Simulink  
- [ ] MPC controller implementation and tuning  
- [ ] Constraint handling (current/voltage limits)  
- [ ] Performance comparison vs classical PI control  
- [ ] Future extension: Hardware-in-the-loop validation  

---

## Future Improvements

Planned next steps include:

- Adding inverter switching constraints  
- Implementing real-time capable MPC solvers  
- Testing under load torque disturbances  
- Extending to sensorless PMSM control  
- Experimental validation on drive hardware  

---

## Engineering Relevance

This project aligns strongly with real-world applications in:

- Industrial drive control systems  
- Electric propulsion and automation  
- Advanced constrained control methods  
- ABB-style motor drive R&D workflows  

---

## Author

**Manish Bhattarai**  
Electronics Engineering Student – Metropolia University of Applied Sciences  
Focus: Control Engineering, Motor Drives, Model Predictive Control  

---

*This project is under active development. Contributions, feedback, and suggestions are welcome.*
