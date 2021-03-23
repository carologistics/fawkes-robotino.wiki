# Simulation Setup instructions

This document describes how to get started with the RCLL Simulation.
It assumes that you have access to all repositories and that you have installed all dependencies.

## Workspace setup
On the lab machine:
1. Create an SSH key and add it to your GitHub account
1. Get the SSH fingerprint from github.com:

       ssh-keyscan github.com >> ~/.ssh/known_hosts

1. Run ansible:

       ansible-pull -i localhost, -U git@github.com:carologistics/ansible.git -C common/simulation-setup --skip-tags packages,services simulation-setup.yml

   This should set up the following:
   * The fawkes-robotino repository in `~/fawkes-robotino`
   * The ROS workspace in `~/catkin_ws`
   * The RefBox in `~/rcll-refbox` (note that it currently uses an old branch that is compatible with Gazebo)
   * The Gazebo RCLL plugins in `~/gazebo-rcll`
   * Bash environment setup in `~/.bashrc`


## Running the simulation

1. `$ cd $FAWKES_DIR/bin; ./gazsim.bash -r -k --mongodb -n 1 -a`
    (See `./gazsim.bash -h` for the meaning of the flags)
1. In the newly spawned gnome-terminal, you will find the following tabs:
   1. gazebo
   1. general roscore
   1. roscore of robot 1
   1. move base of robot 1
   1. refbox
   1. refbox shell (use this to control the game)
   1. fawkes on robot 1 (check for log output)
   1. fawkes simulation communication
1. Switch to the refbox shell, then
   1. Press F4 -> CYAN -> Carologistics
   1. Press Space
   1. Press F3 -> PRODUCTION
1. The robot(s) should start moving now

## Troubleshooting

### Common issues

* If you get an error `FAWKES_DIR is not set` after initial setup, re-start your terminal.

### Re-building simulation code
If the simulation is not working without a clear error, try the following:
1. Run:
   
       gazebo

   If Gazebo *does not* show up, reach out on Slack, something is broken.
2. Otherwise, run

       gazebo $GAZEBO_WORLD_PATH

   If this works, continue with the next step. If not:

       ccache -C; cd ~/gazebo-rcll; make clean all -j4

   If this fails to build because it runs OOM, turn down the number of jobs, e.g., with `-j2`. Then, try again:

       gazebo $GAZEBO_WORLD_PATH

   If this is still not working, reach out on Slack.
3. Run the full simulation (see above). If this still fails, run:

       cd $FAWKES_DIR; make clean all -j`nproc`

   If this is still not working, reach out on Slack.

## Skiller simulator
There are two options to simulate the agent:
* Gazebo simulation with a full physical simulation of the robot.
  * All components that would be used on a real robot are also used in the Gazebo simulation
  * Allows to see what exactly is going on, as the robots actually drive around
  * Also the MPS machines are fully simulated
* Skiller simulation, where most components are mocked away.
  * Only the CLIPS Executive actually runs
  * Faster and less compute-intensive than Gazebo simulation
  * Skills are simulated by blocking for a fixed amount of time; a skill always succeeds
  * No visualization, as no robot actually moves
  * To see what's going on: Use webview, refbox, log files

To use the skiller simulation, you need to switch the refbox to the latest `master` branch (and rebuild). Then, run

    ./gazsim.bash -x start -o -k -r --mongodb -m m-skill-sim-clips-exec 

Note that if you switch back to gazebo, you need to check out `common/pre-opcua-refbox-f33` again.
