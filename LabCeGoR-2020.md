Lab course at the KBSG in the winter term 2020/2021, see also [the KBSG website](https://kbsg.rwth-aachen.de/teaching/2020-ws/laboratories/labcegor/).

# Meetings
* Nov 11: Intro Meeting ([slides](labcegor/intro.pdf))
* Nov 18: Goal Reasoning Fundamentals ([slides](labcegor/clips-exec-fundamentals.pdf)) and CLIPS Executive Implmentation ([slides](labcegor/clips-exec-implementation.pdf))
* Nov 25: Simulation Setup

# Setup instructions

# Running the simulation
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
