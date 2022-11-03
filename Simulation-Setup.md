# Simulation Setup instructions

This document describes how to get started with the RCLL Simulation.
It assumes that you have access to all repositories and that you have installed all dependencies.

## Workspace setup
On the lab machine:
1. Create an SSH key and add it to your GitHub account
1. Get the SSH fingerprint from github.com:

       ssh-keyscan github.com >> ~/.ssh/known_hosts

1. Run ansible:

       ansible-pull -i localhost, -U git@github.com:carologistics/ansible.git -C tviehmann/labcegor22 --skip-tags packages,services,gazebo simulation-setup.yml

   This should set up the following:
   * The fawkes-robotino repository in `~/fawkes-robotino`
   * The ROS workspace in `~/catkin_ws`
   * The RefBox in `~/rcll-refbox`
   * The Gazebo RCLL plugins in `~/gazebo-rcll`
   * Bash environment setup in `~/.bashrc` (and `~/.carologistics_bashrc`)


## Running the simulation

### Distributed agent:
```
$ cd $FAWKES_DIR/bin; ./gazsim.bash -r -k --mongodb -n 1 -a --refbox-args "--cfg-simulation simulation/gazebo_simulation.yaml"
```

See `./gazsim.bash -h` for the meaning of the flags.

### Central agent:
```
cd $FAWKES_DIR/bin; ./gazsim.bash -r -k -l --central-agent m-central-clips-exec -m gazsim-meta-skiller --refbox-args "--cfg-simulation simulation/gazebo_simulation.yaml"
```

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

### Distributed Agent Skiller Simulation

    ./gazsim.bash -o -r --mongodb -m m-distributed-skill-sim-clips-exec --refbox-args "--cfg-mps mps/mockup_mps.yaml"

### Central Agent Skiller Simulation

    ./gazsim.bash -o -r --mongodb -m m-skill-sim --central-agent m-central-clips-exec --refbox-args "--cfg-mps mps/mockup_mps.yaml"

### Automated Simulation Tests

The development workflow can be supported by automated agent tests. Agents may define test scenarios (see https://github.com/carologistics/fawkes-robotino/blob/master/src/clips-specs/rcll/simtest.clp), which can be run via the supplied srcipts in the tests.d/ directory (see https://github.com/carologistics/fawkes-robotino/blob/master/tests.d/cx-simtest.bash).
The `make` target `integration-test`automatically runs all scripts from `test.d/` and is invoked within our buildkite pipeline.

Any log output is put into `tests.out.d/`, you can observe the running simtest using `tmux a -t gazsim`

Feel free to define your own testbeds to test the core functions of your agents conveniently!

### Useful bash macros

```
function frcss () {                                                             
$FAWKES_DIR/bin/./gazsim.bash -x kill; $FAWKES_DIR/bin/./gazsim.bash -r -k -o  --central-agent m-central-clips-exec -m m-skill-sim -n 1 --refbox-args "--cfg-mps mps/mockup_mps.yaml" "$@"
}
function frcgs () {                                                             
$FAWKES_DIR/bin/./gazsim.bash -x kill; killall gzserver; $FAWKES_DIR/bin/./gazsim.bash -x start -r -k -l --central-agent m-central-clips-exec -m gazsim-meta-skiller --refbox-args "--cfg-simulation simulation/gazebo_simulation.yaml" "$@"
}

```