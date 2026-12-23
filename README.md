# Md Nur-A-Adam Dony

I am a Ph.D. candidate in Electrical and Computer Engineering at Tennessee Technological University, advised by Prof. Syed Ali Asad Rizvi.

I study how autonomous systems can learn from data while satisfying safety and stability constraints. My research combines reinforcement learning, control barrier functions, and formal verification, with applications to autonomous vehicles, aircraft, and networked energy systems.

## Research areas

- **Model-free learning control.** Q-learning for linear systems with actuator saturation, using low-and-high gain feedback.
- **Safe learning control.** Q-learning with control barrier functions in Koopman eigenfunction coordinates.
- **VTOL transition control.** Flight-test data, model predictive control, and learning-based hand-off control of a quadplane.
- **Formal verification.** Robustness and liveness of nonblocking discrete event systems.
- **Distributed control.** Formation control of spacecraft, UAVs, and surface vessels.
- **Networked energy systems.** Battery state-of-charge balancing, degradation-aware dispatch, and microgrid control.

## Featured projects

### Safe and model-free learning control

| Repository | What it contains |
|---|---|
| [Safe-Koopman-Qlearning](https://github.com/AdamDony/Safe-Koopman-Qlearning) | SafeQ. Model-free, optimal, and safe Q-learning in Koopman eigenfunction coordinates. MATLAB studies and a real-time controller for the Quanser QCar. |
| [Koopman-Observables-EDMD](https://github.com/AdamDony/Koopman-Observables-EDMD) | Extended dynamic mode decomposition with different sets of observables. Compares the region of attraction estimate that each set gives. |

### Quadplane VTOL transition

| Repository | What it contains |
|---|---|
| [quadplane-px4-flight-data](https://github.com/AdamDony/quadplane-px4-flight-data) | Open dataset. PX4 flight-test telemetry, CFD, and structural data of a small quadplane through both transitions. |
| [quadplane-hot](https://github.com/AdamDony/quadplane-hot) | A history-conditioned transformer for safe hand-off control. Code, trained networks, and all results of the paper. |
| [quadplane-mpc-handoff](https://github.com/AdamDony/quadplane-mpc-handoff) | Model predictive hand-off control with a PX4 software-in-the-loop setup. |

### Energy storage

| Repository | What it contains |
|---|---|
| [bess-degradation-dispatch](https://github.com/AdamDony/bess-degradation-dispatch) | Degradation-aware dispatch of networked battery energy storage on IEEE 33-bus and 69-bus feeders. |

### Earlier work on distributed control

| Repository | What it contains |
|---|---|
| [Synchronization-of-Spacecraft](https://github.com/AdamDony/Synchronization-of-Spacecraft) | Formation flying and attitude synchronization of spacecraft. |
| [Tracking-control-of-vertical-taking-off-and-landing-vehicles-with-parametric-uncertainty](https://github.com/AdamDony/Tracking-control-of-vertical-taking-off-and-landing-vehicles-with-parametric-uncertainty) | Adaptive tracking control of a quadrotor with unknown mass and inertia. |
| [WAVM](https://github.com/AdamDony/WAVM) | Distributed tracking control of wave-adaptive modular vessels. |

## Publications

### Journal articles

1. M. N. A. A. Dony and M. A. Islam, "Safe longitudinal hand-off control of a quadplane VTOL across an uncertain plant family with a history-conditioned transformer," *Neurocomputing*, vol. 714, 135783, 2027. [doi:10.1016/j.neucom.2026.135783](https://doi.org/10.1016/j.neucom.2026.135783)
2. M. N. A. A. Dony and M. A. Islam, "Transition control of a quadplane VTOL on a flight-identified model: A polytopic Lyapunov certificate and a barrier filter on measured lift," *IFAC Journal of Systems and Control*, vol. 38, 100460, 2026. [doi:10.1016/j.ifacsc.2026.100460](https://doi.org/10.1016/j.ifacsc.2026.100460)
3. M. A. Islam, M. N. A. A. Dony, M. Hasan, and S. G. M. Hossain, "Flight-test characterization of quadplane hover-to-forward-flight transition: A single-flight case study," *IEEE Journal on Miniaturization for Air and Space Systems*, 2026, early access. [doi:10.1109/JMASS.2026.3745464](https://doi.org/10.1109/JMASS.2026.3745464)
4. M. E. Khallil, A. Al Mamun, M. N. A. A. Dony, M. G. Hasan, and M. J. Hossen, "Adaptive, degradation-aware, and safety-constrained power allocation for state-of-charge balancing in networked battery energy storage systems," *Sustainable Energy, Grids and Networks*, vol. 48, 102566, 2026. [doi:10.1016/j.segan.2026.102566](https://doi.org/10.1016/j.segan.2026.102566)
5. M. N. A. A. Dony, B. Arhin, B. E. Wilson, and E. A. Nyantakyi, "Finite-time event-triggered distributed cooperative secondary control for islanded microgrids with plug-and-play capability and communication delay robustness," *Journal of Power, Energy, and Control*, vol. 3, no. 2, pp. 123-146, 2026. [doi:10.62777/pec.v3i2.118](https://doi.org/10.62777/pec.v3i2.118)
6. B. E. Wilson, B. Arhin, M. N. A. A. Dony, and E. A. Nyantakyi, "Observer-assisted compensation of three-phase current unbalance in Scott-transformer railway power systems using back-to-back converters," *Journal of Power, Energy, and Control*, vol. 3, no. 2, pp. 102-122, 2026. [doi:10.62777/pec.v3i2.117](https://doi.org/10.62777/pec.v3i2.117)
7. M. N. A. A. Dony and B. Arhin, "Data-driven distributed battery state-of-charge balancing using neural network-based open circuit voltage learning," *IFAC Journal of Systems and Control*, vol. 36, 100415, 2026. [doi:10.1016/j.ifacsc.2026.100415](https://doi.org/10.1016/j.ifacsc.2026.100415)
8. M. N. A. A. Dony and W. Dong, "Distributed robust formation flying and attitude synchronization of spacecraft," *Journal of Aerospace Engineering*, vol. 34, no. 3, 04021015, 2021. [doi:10.1061/(ASCE)AS.1943-5525.0001262](https://doi.org/10.1061/%28ASCE%29AS.1943-5525.0001262)
9. W. Dong, M. N. A. A. Dony, and M. Rafat, "Tracking control of vertical taking-off and landing vehicles with parametric uncertainty," *International Journal of Adaptive Control and Signal Processing*, vol. 34, no. 9, pp. 1294-1307, 2020. [doi:10.1002/acs.3143](https://doi.org/10.1002/acs.3143)

### Conference papers

1. M. A. Islam, S. G. M. Hossain, and M. N. A. A. Dony, "LMI-certified safe control for hover-to-forward-flight transition of a quadplane VTOL via control barrier functions," *AIAA SciTech Forum*, Orlando, FL, Jan. 2027. Accepted, to appear.
2. M. N. A. A. Dony, S. A. A. Rizvi, and Z. Lin, "Model-free low-and-high gain Q-learning for discrete-time linear systems with actuator saturation," *65th IEEE Conference on Decision and Control (CDC)*, 2026. Accepted, to appear.
3. M. N. A. A. Dony and S. A. A. Rizvi, "Efficient robustness verification for non-blocking discrete event systems," *American Control Conference (ACC)*, pp. 3603-3608, 2026.
4. M. N. A. A. Dony, M. E. Khallil, and M. S. Ali, "Adaptive reinforcement learning with control barrier functions for safe state avoidance in discrete event systems," *8th IEOM Bangladesh International Conference on Industrial Engineering and Operations Management*, Dec. 2025. [doi:10.46254/BA08.20250300](https://doi.org/10.46254/BA08.20250300)
5. M. E. Khallil, M. A. Islam, M. N. A. A. Dony, and M. S. Ali, "Comparative analysis of LSTM and PINN for internal resistance estimation in lithium-ion batteries," *8th IEOM Bangladesh International Conference on Industrial Engineering and Operations Management*, Dec. 2025. [doi:10.46254/BA08.20250259](https://doi.org/10.46254/BA08.20250259)
6. M. N. A. A. Dony, M. Rafat, and W. Dong, "Distributed command-filtered robust tracking control of wave-adaptive modular vessel with uncertainty," *American Control Conference (ACC)*, pp. 2118-2123, 2020. [doi:10.23919/ACC45564.2020.9147520](https://doi.org/10.23919/ACC45564.2020.9147520)

### Preprints

1. M. N. A. A. Dony and B. Arhin, "Safe model-free Q-learning for discrete-time fully cooperative multi-input systems with state and control constraints via control barrier functions," Research Square, Mar. 2026. [doi:10.21203/rs.3.rs-9108014/v1](https://doi.org/10.21203/rs.3.rs-9108014/v1)
2. M. N. A. A. Dony, "Integrating Koopman theory and Lyapunov stability for enhanced model predictive control in nonlinear system," Jan. 2024. [doi:10.13140/RG.2.2.17950.31046](https://doi.org/10.13140/RG.2.2.17950.31046)

See also [Google Scholar](https://scholar.google.com/citations?user=PYBP7q4AAAAJ).

## Education

| Degree | University | Year |
|---|---|---|
| Ph.D. in Electrical and Computer Engineering | Tennessee Technological University | Expected Summer 2027 |
| M.S. in Electrical Engineering | The Pennsylvania State University | 2025 |
| M.S. in Electrical Engineering | The University of Texas Rio Grande Valley | 2021 |
| B.Sc. in Electrical and Electronic Engineering | Rajshahi University of Engineering and Technology | 2016 |

## Honors

- Karzai-Motevalli Family Endowed Award, Tennessee Technological University, 2026 to 2027
- Renewable Departmental Scholarship, Tennessee Technological University, 2026 to present
- Winner, Research and Creative Inquiry Symposium, Tennessee Technological University, April 2026
- Student Travel Grant, American Control Conference, IEEE Control Systems Society, 2026
- Presidential Graduate Research Fellowship, The University of Texas Rio Grande Valley, 2019 to 2021
- G. L. Ranganath Scholarship, The University of Texas Rio Grande Valley, 2019 to 2021
- Technical Merit Award, Rajshahi University of Engineering and Technology, 2016

## Teaching and service

- **Teaching assistant:** Digital Control Systems (Tennessee Tech), Introduction to Robotics (Penn State), Automatic Control, Communication Theory, and Electrical Circuits (UTRGV)
- **Journal reviewer:** IEEE Transactions on Automatic Control, IEEE Transactions on Systems, Man, and Cybernetics: Systems, ISA Transactions
- **Conference reviewer:** American Control Conference, IEEE Conference on Decision and Control

## Technical skills

- **Programming and numerical computing:** Python, MATLAB, Simulink, C++, NumPy, SciPy
- **Optimization and learning:** CVX, CVXPY, Gurobi, PyTorch
- **Robotics and simulation:** ROS, ROS 2, Gazebo, PX4, Quanser QCar, QLabs, NVIDIA Jetson

## Contact

- Email: mdony42@tntech.edu
- Google Scholar: [scholar.google.com/citations?user=PYBP7q4AAAAJ](https://scholar.google.com/citations?user=PYBP7q4AAAAJ)
- Department of Electrical and Computer Engineering, Tennessee Technological University, Cookeville, TN, USA
