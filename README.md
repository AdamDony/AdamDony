# Md Nur-A-Adam Dony

I am a PhD candidate in Electrical and Computer Engineering at Tennessee Technological University. I work in the Safe Autonomy Lab with Prof. Syed Ali Asad Rizvi.

I study control methods that learn from data and keep the system safe while they learn. My work covers model-free reinforcement learning control, control barrier functions, Koopman operator methods, and transition control of VTOL aircraft.

## Research areas

- **Model-free learning control.** Q-learning for linear systems with actuator saturation, using low-and-high gain feedback.
- **Safe learning control.** Q-learning with control barrier functions in Koopman eigenfunction coordinates.
- **VTOL transition control.** Flight-test data, model predictive control, and learning-based hand-off control of a quadplane.
- **Distributed control.** Formation control of spacecraft, UAVs, and surface vessels.
- **Energy storage.** State-of-charge balancing and degradation-aware dispatch of battery systems.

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

## Selected publications

### Journal papers

1. M. N.-A.-A. Dony and M. A. Islam, "Safe longitudinal hand-off control of a quadplane VTOL across an uncertain plant family with a history-conditioned transformer," *Neurocomputing*, vol. 714, 135783, 2027. [doi:10.1016/j.neucom.2026.135783](https://doi.org/10.1016/j.neucom.2026.135783)
2. M. N.-A.-A. Dony and M. A. Islam, "Transition control of a quadplane VTOL on a flight-identified model: A polytopic Lyapunov certificate and a barrier filter on measured lift," *IFAC Journal of Systems and Control*, vol. 38, 100460, 2026. [doi:10.1016/j.ifacsc.2026.100460](https://doi.org/10.1016/j.ifacsc.2026.100460)
3. M. A. Islam, M. N.-A.-A. Dony, M. Hasan, and S. G. M. Hossain, "Flight-test characterization of quadplane hover-to-forward-flight transition: A single-flight case study," *IEEE Journal on Miniaturization for Air and Space Systems*, 2026. [doi:10.1109/JMASS.2026.3745464](https://doi.org/10.1109/JMASS.2026.3745464)
4. M. N.-A.-A. Dony and B. Arhin, "Data-driven distributed battery state-of-charge balancing using neural network-based open circuit voltage learning," *IFAC Journal of Systems and Control*, vol. 36, 100415, 2026. [doi:10.1016/j.ifacsc.2026.100415](https://doi.org/10.1016/j.ifacsc.2026.100415)
5. M. E. Khallil, A. Al Mamun, M. N.-A.-A. Dony, M. G. Hasan, and M. J. Hossen, "Adaptive, degradation-aware, and safety-constrained power allocation for state-of-charge balancing in networked battery energy storage systems," *Sustainable Energy, Grids and Networks*, vol. 48, 102566, 2026. [doi:10.1016/j.segan.2026.102566](https://doi.org/10.1016/j.segan.2026.102566)
6. M. N.-A.-A. Dony and W. Dong, "Distributed robust formation flying and attitude synchronization of spacecraft," *Journal of Aerospace Engineering*, vol. 34, no. 3, 04021015, 2021. [doi:10.1061/(ASCE)AS.1943-5525.0001262](https://doi.org/10.1061/(ASCE)AS.1943-5525.0001262)
7. W. Dong, M. N.-A.-A. Dony, and M. Rafat, "Tracking control of vertical taking-off and landing vehicles with parametric uncertainty," *International Journal of Adaptive Control and Signal Processing*, vol. 34, no. 9, pp. 1294-1307, 2020. [doi:10.1002/acs.3143](https://doi.org/10.1002/acs.3143)

### Conference papers

1. M. N.-A.-A. Dony, S. A. A. Rizvi, and Z. Lin, "Model-free low-and-high gain Q-learning for discrete-time linear systems with actuator saturation," *IEEE Conference on Decision and Control (CDC)*, 2026.
2. M. A. Islam, M. N.-A.-A. Dony, and S. G. M. Hossain, "LMI-certified safe control for hover-to-forward-flight transition of a quadplane VTOL via control barrier functions," *AIAA SciTech Forum*, 2027. Accepted.
3. M. N.-A.-A. Dony, M. Rafat, and W. Dong, "Distributed command filtered robust tracking control of wave-adaptive modular vessel with uncertainty," *American Control Conference (ACC)*, 2020, pp. 2118-2123. [doi:10.23919/ACC45564.2020.9147520](https://doi.org/10.23919/ACC45564.2020.9147520)

The full list is on [Google Scholar](https://scholar.google.com/citations?user=PYBP7q4AAAAJ).

## Contact

- Email: mdony42@tntech.edu
- Google Scholar: [scholar.google.com/citations?user=PYBP7q4AAAAJ](https://scholar.google.com/citations?user=PYBP7q4AAAAJ)
- Department of Electrical and Computer Engineering, Tennessee Technological University, Cookeville, TN, USA
