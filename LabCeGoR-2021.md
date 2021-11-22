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

If you completed the tasks above, provide me with a link to a corresponding buildkite build and move on to task 2.

### Task 2: Production
Pull the latest revision  of `common/labcegor21` and the latest fawkes `master`. There you find a similar structure to the one from the visitall task:
1. The default agent that is started by the clips-executive is  now called `rcll-labcegor21` (see `fawkes-robotino/cfg/conf.d/clips-executive.yaml`)
2. The agent specification for that agent can be found in `fawkes-robotino/cfg/conf.d/labcegor21-agent.yaml`.
3. Some skeleton code can be found in `fawkes-robotino/src/clips-specs/rcll-labcegor21/`, which lets a robot drive to the cap station C-CS1 to buffer a cap. You might find the `fixed-sequence.clp` helpful as it contains plans for most of the sub-tasks you need to solve. You can of course change them as you please.
4. The old refbox-shell is now replaced by a webfrontend (`rcll-refbox-frontend`). In order to use it, make sure to add the correct path to your `.bashrc` (by adding a line `export RCLL_REFBOX_FRONTEND_DIR=~/rcll-refbox-frontend`).

Your task is to build an agent that can produce the orders that are given by the refbox, the rules of the game can be [found here](https://github.com/robocup-logistics/rcll-rulebook/releases). You can follow along the following milestones to achieve this:

a) Get familiar with the current behavior of that agent

b) Adapt the agent to control a robot to produce a simple product to completion

c) Collaborate with multiple robots to complete a product

d) Build multiple orders simultaneously