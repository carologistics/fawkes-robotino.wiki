Lab course at the KBSG in the winter term 2021/2022, see also [the KBSG website](https://kbsg.rwth-aachen.de/teaching/2021-ws/labcegor/).

# Meetings
* Oct 13: Intro Meeting ([slides](labcegor2021/intro.pdf))
* Oct 18: Goal Reasoning Fundamentals ([slides](labcegor2021/clips-exec-fundamentals.pdf)), CLIPS Executive Implmentation ([slides](labcegor2021/clips-exec.pdf)), [CLIPS code example](labcegor2021/hanoi.zip) and [CLIPS manual](http://clipsrules.sourceforge.net/documentation/v640/bpg.pdf)
* Oct 25: Simulation Setup

# Setup instructions
## Setting up your account and VNC
See instructions here: [[ KBSG-VNC ]]

## Workspace setup
See instructions here: [[ Simulation-Setup ]]

## Group Assignment
* Group 1: Anna, Jonathan, Tarek
* Group 2: Christina, Dominik
* Group 3: Alessandra, David
* Group 4: Achim, Donijor

### Task 1: Visit-All
In order to get used to working with the Clips Executive, the first task is to write an agent that visits all machines on the field.
You can use the fawkes-robotino branch `common/labcegor21` as baseline.
There you can find an agent that lets the first robot drive to a base station.
The configuration for the agent can be found in `fawkes-robotino/cfg/conf.d/visitall-agent.yaml`

a) Get familiar with the current behavior of that agent, focus on the main components that are located in `fawkes-robotino/src/clips-specs/visit-all/`

b) Adapt the agent to control a robot, such that it visits all machines of your team

c) Use more than one robot to visit all machines of your team