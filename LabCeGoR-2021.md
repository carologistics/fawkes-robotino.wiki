Lab course at the KBSG in the winter term 2021/2022, see also [the KBSG website](https://kbsg.rwth-aachen.de/teaching/2021-ws/labcegor/).

# Meetings
* Oct 13: Intro Meeting ([slides](labcegor2021/intro.pdf))
* Oct 18: Goal Reasoning Fundamentals ([slides](labcegor2021/clips-exec-fundamentals.pdf)), CLIPS Executive Implmentation ([slides](labcegor2021/clips-exec.pdf)), [CLIPS code example](labcegor2021/hanoi.zip) and [CLIPS manual](http://clipsrules.sourceforge.net/documentation/v640/bpg.pdf)
* Oct 25: Simulation Setup

# Setup instructions
## Setting up your account and VNC
1. Connect to kirk:

       ssh $USER@kirk.kbsg.rwth-aachen.de

   Your username is the first letter of your first name plus your last name (e.g., `tviehmann`).
2. Change your password:

       passwd

3. Set a VNC password:

       vncpasswd

   VNC passwords are not stored in a safe way. Use a throw-away password!

## SSH key setup for your local machine
On your local machine:
1. Generate an SSH key if you don't have one yet:

       ssh-keygen

2. Copy the key onto kirk:

       ssh-copy-id $USER@kirk.kbsg.rwth-aachen.de

## Workspace setup
On the lab machine:
1. Create an SSH key and add it to your GitHub account
1. Get the SSH fingerprint from github.com:

       ssh-keyscan github.com >> ~/.ssh/known_hosts

1. Run ansible:

       ansible-pull -i localhost, -U git@github.com:carologistics/ansible.git -C common/simulation-setup --skip-tags packages,services simulation-setup.yml

## Group Assignment
* Group 1: Anna, Jonathan Tarek
* Group 2: Christina, Dominik
* Group 3: Alessandra, David
* Group 4: Achim, Donijor


# Running the simulation

## Distributed Agent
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

## Central Agent
1. Run ansible again to fetch the latest changes. You also need to run a clean build:

       ansible-pull -i localhost, -U git@github.com:carologistics/ansible.git -C common/simulation-setup --skip-tags packages,services -e '{ clean_build: true}'  simulation-setup.yml

   You only need to do this once.
2. Run the simulation as above, but with an adapted command:

       ./gazsim.bash -x start -k -r -n 1 --mongodb --central-agent m-central-clips-exec -m gazsim-meta-skiller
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

    ./gazsim.bash -x start -o -k -r -n 1 --mongodb --central-agent m-central-clips-exec -m m-skill-sim

Note that if you switch back to gazebo, you need to check out `common/pre-opcua-refbox-f33` again.