Lab course at the KBSG in the winter term 2021/2022, see also [the KBSG website](https://kbsg.rwth-aachen.de/teaching/2021-ws/labcegor/).

# Meetings
* Oct 13: Intro Meeting ([slides](labcegor2021/intro.pdf))
* Oct 18: Goal Reasoning Fundamentals ([slides](labcegor2021/clips-exec-fundamentals.pdf)), CLIPS Executive Implmentation ([slides](labcegor2021/clips-exec.pdf)), [CLIPS code example](labcegor2021/hanoi.zip) and [CLIPS manual](http://clipsrules.sourceforge.net/documentation/v640/bpg.pdf)
* Oct 25: Simulation Setup

# Setup instructions
## Setting up your account and VNC
See instructions here: [[ KBSG-VNC ]]
## Workspace setup
On the lab machine:
1. Create an SSH key and add it to your GitHub account
1. Get the SSH fingerprint from github.com:

       ssh-keyscan github.com >> ~/.ssh/known_hosts

1. Run ansible:

       ansible-pull -i localhost, -U git@github.com:carologistics/ansible.git --skip-tags packages,services simulation-setup.yml

## Group Assignment
* Group 1: Anna, Jonathan, Tarek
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

## Simulation Setup
See instructions here: [[ Simulation-Setup ]]
