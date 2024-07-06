1. Install ROS Kinetic (recommended: “Desktop-Full Install”) following [these instructions](http://wiki.ros.org/kinetic/Installation/Ubuntu).
2. We work with Catkin Command Line Tools to build packages in the workspace. They can be installed with apt-get following [these instructions](https://catkin-tools.readthedocs.io/en/latest/installing.html#installing-on-ubuntu-with-apt-get).

3. Setup your catkin workspace:
```console
$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws/src/
$ catkin_init_workspace
$ cd ~/catkin_ws/
$ catkin build
$ source devel/setup.bash
$ echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
$ source ~/.bashrc
```

4. Clone the `crazyflie_nmpc` project into your catkin workspace:
```console
$ cd ~/catkin_ws/src/
$ git clone https://github.com/bcbarbara/crazyflie_nmpc
```

5. Initialize all submodules:
```console
$ cd ~/catkin_ws/src/crazyflie_nmpc/acados/
$ git submodule update --init --recursive
```

6. Build and install `acados`:
```console
$ mkdir -p build
$ cd build
$ cmake -DACADOS_WITH_QPOASES=ON .. # add more optional arguments e.g. -DACADOS_WITH_OSQP=OFF/ON -DACADOS_INSTALL_DIR=<path_to_acados_installation_folder> above
$ make install -j4
```

7. Install `acados` Python interface. 
Recommended: Create a Python virtual environment using `venv`:
```console
$ python3 -m venv env
$ source env/bin/activate # source the environment
$ cd ~/catkin_ws/src/crazyflie_nmpc/acados/interfaces/acados_template/
$ pip3 install -e
```

8. Add the path to the compiled shared libraries `libacados.so`, `libblasfeo.so`, `libhpipm.so` to `LD_LIBRARY_PATH` (default path is <acados_root/lib>) by including these lines to your `.bashrc`/`.zshrc`:

```console
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:"<acados_root>/lib"
export ACADOS_SOURCE_DIR="<acados_root>"
```

9. Now you are able to generate the RTI instance tailored for the crazyflie NMPC in the `scripts` folder:
```console
$ cd ~/catkin_ws/src/crazyflie_nmpc/crazyflie_controller/scripts/crazyflie_full_model/
$ python3 generate_c_code.py
```

10. Then use the `catkin build` command to compile your workspace.
