### Install on Ubuntu 16.04 LTS with ROS Kinetic
***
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
$ cd acados/
$ git submodule update --init --recursive
```

6. Build and install `acados`:
```console
$ make -j4
```
> **Note** Set the appropriate `BLASFEO_TARGET` and `HPIPM_TARGET` via `<acados_root>/Makefile.local` file. For a list of supported targets, we refer to the [BLASFEO documentation](https://github.com/giaf/blasfeo/blob/master/README.md). It is also recommended to add the flag `ACADOS_WITH_QPOASES=1` to the `Makefile.local`.

7. Install `acados` Python interface with Python 3.6 
```console
$ cd ~/catkin_ws/src/crazyflie_nmpc/acados/interfaces/acados_template/
$ pip3 install .
```

8. In order to be able to successfully render C code templates, you need to download the `t_renderer` binaries for your platform from [here](https://github.com/acados/tera_renderer/releases/) and place them in `<acados_root>/bin`.
> **Note** Please strip the version and platform from the binaries (e.g. `t_renderer-v0.0.20 -> t_renderer`).

> **Note** Notice that you might need to make `t_renderer` executable. 

9. Run `export ACADOS_SOURCE_DIR=<acados_root>` such that the location of acados will be known to the Python package at run time.

10. Additionally, you will have to make sure that the environment variable `LD_LIBRARY_PATH` contains the path to `libacados.so` (default path is `<acados_root/lib>`).

11. Now you are able to generate the RTI instance tailored for the crazyflie NMPC in the `scripts` folder:
```console
$ cd ~/catkin_ws/src/crazyflie_nmpc/crazyflie_controller/scripts/crazyflie_full_model/
$ python3 generate_c_code.py
```

12. Then use the `catkin build` command to compile your workspace.
