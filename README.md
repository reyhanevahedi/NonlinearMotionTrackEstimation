# NonlinearMotionTrackEstimation

Nonlinear State Estimation for Mobile Robots with EKF and Particle Filters; Evaluated recursive state estimation through sensor fusion, while considering different noise levels, and initial-state uncertainties. 

Project Overview:

This project implements nonlinear state estimation for a differential-drive mobile robot using the Extended Kalman Filter (EKF) and Particle Filter (PF). The robot's dynamic model was discretized using a first-order Euler approximation, and the EKF was implemented with Jacobian-based linearization to estimate position, orientation, linear velocity, and angular velocity under process and measurement noise.
The project evaluates state estimation under different measurement configurations and initial conditions, examining the effects of measurement availability, initialization errors, and system noise on estimation performance. A Particle Filter was also implemented to estimate the robot's state through sequential Monte Carlo sampling, enabling a comparison with the EKF in terms of estimation behavior and computational considerations.
