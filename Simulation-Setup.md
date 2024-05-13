# Simulation Setup instructions

This document describes how to get started with the RCLL Simulation.
It assumes that you have access to all repositories and that you have installed all dependencies.

## Workspace setup
On the lab machine:
1. Create an SSH key and add it to your GitHub account
1. Get the SSH fingerprint from github.com:

       ssh-keyscan github.com >> ~/.ssh/known_hosts

1. Run ansible:

       ansible-pull -i localhost, -U git@github.com:carologistics/ansible.git --skip-tags packages,services,gazebo simulation-setup.yml

   This should set up the following:
   * The fawkes-robotino repository in `~/fawkes-robotino`
   * The RefBox in `~/rcll-refbox`
   * Bash environment setup in `~/.bashrc` (and `~/.carologistics_bashrc`)

## Skiller simulator
There are two options to simulate the agent:
* Skiller simulation, where most components are mocked away.
  * Only the CLIPS Executive actually runs
  * Skills are simulated by blocking for a fixed amount of time; a skill always succeeds
  * To see what's going on: Use webview, refbox, log files

### Central Agent Skiller Simulation

    ./gazsim.bash -o  --mongodb -m m-skill-sim --central-agent m-central-clips-exec --refbox-args "--cfg-mps mps/mockup_mps.yaml"

Alternativeley, the `frcss` macro should also do the same.

### Automated Simulation Tests

The development workflow can be supported by automated agent tests. Agents may define test scenarios (see https://github.com/carologistics/fawkes-robotino/blob/master/src/clips-specs/rcll-central/simtest.clp), which can be run via the supplied sceipts in the tests.d/ directory (see https://github.com/carologistics/fawkes-robotino/blob/master/tests.d/cx-central-simtest.bash).
The `make` target `integration-test`automatically runs all scripts from `test.d/` and is invoked within our buildkite pipeline.

Any log output is put into `tests.out.d/`, you can observe the running simtest using `tmux a -t gazsim`

Feel free to define your own testbeds to test the core functions of your agents conveniently!

# Outdated Stuff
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

    ./gazsim.bash -o  --mongodb -m m-skill-sim --central-agent m-central-clips-exec --refbox-args "--cfg-mps mps/mockup_mps.yaml"

### Automated Simulation Tests

The development workflow can be supported by automated agent tests. Agents may define test scenarios (see https://github.com/carologistics/fawkes-robotino/blob/master/src/clips-specs/rcll/simtest.clp), which can be run via the supplied sceipts in the tests.d/ directory (see https://github.com/carologistics/fawkes-robotino/blob/master/tests.d/cx-simtest.bash).
The `make` target `integration-test`automatically runs all scripts from `test.d/` and is invoked within our buildkite pipeline.

Any log output is put into `tests.out.d/`, you can observe the running simtest using `tmux a -t gazsim`

Feel free to define your own testbeds to test the core functions of your agents conveniently!

### Useful bash macros

```
function frcss () {                                                             
$FAWKES_DIR/bin/./gazsim.bash -x kill; $FAWKES_DIR/bin/./gazsim.bash -o  --mongodb -m m-skill-sim --central-agent m-central-clips-exec --refbox-args "--cfg-mps mps/mockup_mps.yaml"
}

```


