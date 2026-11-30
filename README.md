# Mixed-Autonomous Traffic with TraCL
I simulated mixed traffic consisting of conventional human-driven vehicles and CACC-equipped autonomous vehicles in SUMO. Using TraCI and Python, I evaluated three CACC penetration scenarios (0%, 50%, and 100%) to compare average vehicle travel times.
# Parameters
1. CAV 
Car-following model: CACC
Minimum gap: 1.50 m
Acceleration: 2.9 m/s²
Deceleration: 7.5 m/s²
Reaction time (tau): 0.6 s
Lane-changing model: LC2013

2. Normal Vehicles
Car-following model: IDM
Minimum gap: 2.00 m
Acceleration: 1.0 m/s²
Deceleration: 2.0 m/s²
Reaction time (tau): 1.5 s
Lane-changing model: LC2013
