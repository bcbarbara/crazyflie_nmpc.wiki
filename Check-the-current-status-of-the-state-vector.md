The NMPC state vector is composed of 13 states, which are:
* **position** w.r.t. Earth [x y z]^T
* **quaternion** [qw qx qy qz]^T
* **linear velocity** w.r.t. body-frame [vbz vby vbz]^T
* **angular velocity** [wx wy wz]^T

The position vector is built based on the mocap data, the quaternions are calculated based on the euler angles of the stabilizer, the linear velocities are estimated using a second-order Butterworth filter, and finally the angular velocity vector gathers the information of the Crazyflie's gyroscope.  

Thus, for checking the status of the state vector use:
```console
$ roslaunch crazyflie_controller meas_vector.launch
```