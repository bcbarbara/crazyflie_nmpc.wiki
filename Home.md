### crazyflie_nmpc, a real-time NMPC for position control of the Crazyflie
***

Welcome to the `crazyflie_nmpc` wiki!


<img src="https://user-images.githubusercontent.com/50755258/71782226-319c7500-2fd8-11ea-9a17-0ff41318a195.JPG" alt="drawing" width="800"/>

This ROS stack contains the implementation of an efficient position controller for the Crazyflie 2.1 based on real-time NMPC with time-delay compensation and bounds enforcement on the actuators. Due to the limited computational resources onboard, an offboard control architecture is proposed. It is implemented using the recently released high-performance software package [`acados`](https://github.com/acados/acados), which exploits the real-time iteration (RTI) scheme with Gauss-Newton Hessian approximation. The quadratic problems (QPs) arising in the NMPC formulation are solved with [`HPIPM`](https://github.com/giaf/hpipm), an interior-point method solver, built upon the linear algebra library [`BLASFEO`](https://github.com/giaf/blasfeo), hand-optimized for the multiple CPU architectures. 
<br><br>

**Disclaimer:** This stack is for use with the real Crazyflie only. There is no support for simulation.



