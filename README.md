# Mixed-Autonomous Traffic with TraCL
I simulated mixed traffic consisting of conventional human-driven vehicles and Connected and Automated Vehicle (CAV) in SUMO. Using TraCI and Python, I evaluated three CAV penetration scenarios (0%, 50%, and 100%) to compare average vehicle travel times.
# Parameters
1. CAV 
Car-following model: CACC,
Minimum gap: 1.50 m,
Acceleration: 2.9 m/s²,
Deceleration: 7.5 m/s²,
Reaction time (tau): 0.6 s,
Lane-changing model: LC2013

2. Normal Vehicles
Car-following model: IDM,
Minimum gap: 2.00 m,
Acceleration: 1.0 m/s²,
Deceleration: 2.0 m/s²,
Reaction time (tau): 1.5 s,
Lane-changing model: LC2013

# SUMO Driver State Model parameters
1. Driver State Device: has.driverState.device = true – Enables the driver state model for the vehicle.

2. Maximum Reaction Time: maximalReactionTime = 0.5 – Sets the maximum driver reaction time to 0.5 seconds.

3. Initial Awareness: initialAwareness = 1.1 – Defines the driver's initial awareness level.

4. Error Time Scale Coefficient: errorTimeScaleCoefficient = 100 – Controls the time scale of driver-state errors.

5. Error Noise Intensity Coefficient: errorNoiseIntensityCoefficient = 0.5 – Controls the intensity of random perception errors.

6. Speed Difference Error Coefficient: speedDifferenceErrorCoefficient = 2 – Represents errors in perceiving relative speed differences between vehicles.

7. Headway Error Coefficient: headwayErrorCoefficient = 2 – Represents errors in perceiving the following distance between vehicles.

8. Speed Difference Change Perception Threshold: speedDifferenceChangePerceptionThreshold = 0.5 – Defines the threshold for detecting changes in relative speed.

9. Headway Change Perception Threshold: headwayChangePerceptionThreshold = 0.5 – Defines the threshold for detecting changes in following distance.
    
# Travel time comparison
1. Mixed traffic (CAV + Normal): 294.78 seconds
2. All-autonomous traffic (100% CAV): 253.50 seconds
3. All-normal traffic (100% human-driven): 373.52 seconds
   
# Performance improvement
Using all-normal traffic as the baseline:
- Mixed traffic: Travel time decreases by 21.08%.
- All-autonomous traffic: Travel time decreases by 32.13%.
  
Compared with mixed traffic, all-autonomous traffic reduces travel time by another 14.00%.

## Representation

![Connected and Automated Vehicles in Roadway VR](CAVs.png)
