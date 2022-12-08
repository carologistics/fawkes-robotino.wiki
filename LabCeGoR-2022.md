Lab course at the KBSG in the winter term 2022/2023, see also [the KBSG website](https://kbsg.rwth-aachen.de/teaching/2022-ws/labcegor/).

# Meetings
* Oct 20: Intro Meeting ([slides](labcegor2022/intro.pdf))
* Oct 27: Goal Reasoning Fundamentals ([slides](labcegor2022/clips-exec-fundamentals.pdf)), CLIPS Executive Implmentation ([slides](labcegor2022/clips-exec.pdf)), [CLIPS code example](labcegor2022/hanoi.zip) and [CLIPS manual](http://clipsrules.sourceforge.net/documentation/v630/bpg.pdf)
* Dec 08: Start with Task 2, see the [official rulebook](https://github.com/robocup-logistics/rcll-rulebook/releases/download/2022/rulebook2022.pdf) for details.

# Setup instructions
## Setting up your account and VNC
See instructions here: [[ KBSG-VNC ]]

## Workspace setup
See instructions here: [[ Simulation-Setup ]]

## Group Assignment
* Group 1: Vishwas, Mazhd, Rishabh [[(group 1 wiki)|labcegor22-Group1]]
* Group 2: Ang, Hanbin [[(group 2 wiki)|labcegor22-Group2]]
* Group 3: David, Anis, Falk [[(group 3 wiki)|labcegor22-Group3]]

# Git Usage
Make sure your name and email address (rwth address) is correctly set in the global git config of your lab machine.
```
10:43 $ git config --global user.name
Tarik Viehmann
10:43 $ git config --global user.email
viehmann@kbsg.rwth-aachen.de
```

Further, check [[Workflows]] for guidelines of how to name your branches and how to write commit messages.

# Task 1: Visit-All

In order to get used to working with the Clips Executive, the first task is to write an agent that visits all machines on the field. You can use the fawkes-robotino branch `common/labcegor22` as baseline. There you can find an agent that lets the first robot drive to a base station. The configuration for the agent can be found in `fawkes-robotino/cfg/conf.d/clips-executive.yaml`.

a) Get familiar with the current behavior of that agent, focus on the main components that are located in `fawkes-robotino/src/clips-specs/visit-all/` (for completeness, the clips code of the clips-executive core module can be found on `fawkes-robotino/fawkes/src/plugins/clips-executive/clips`).
A useful tool to see what is currently happening is to look into the frontend of the central agent (`localhost:8091`). Likewise, the log file `debug11_YYYY-MM-DD_HH-MM-SS.log` find out what has happened throughout the execution, `debug11_latest.log` always points to the latest log file.
It may be helpful to revisit the basics of the CLIPS-Executive by looking at the slides from the introductory meeting. 

b) Adapt the agent to control a robot, such that it visits all machines of your team

c) Use more than one robot to visit all machines of your team
