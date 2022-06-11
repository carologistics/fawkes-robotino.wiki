# Starting the Refbox

Navigate(ssh) to the offield/refbox notebook and start a screen session ("sf")

## Refbox frontend
- Navigate to the rcll-refbox-frontend folder
- npm run serve

##  Refbox

- Navigate to rcll-refbox/bin
- Checkout the needed/current branch
- Start the rcll_normal_startup.bash (or something like that) 

## Start Robotino
- Access robotino via ssh
- Start the screen session ("sf")
- launch the ros2 navigation ("TODO: command should be put here")
- ./fawkes m-base-full-ros2 ("TODO: should checked")
- localize as seen in [this guide](https://github.com/carologistics/fawkes-robotino/wiki/Robotino-Access-ROS2-setup)


## Start the central agent
- Access the central agent notebook
- Start/join the screen session ("sf")
- start roscore
- In fawkes-robotino: checkout the needed/current branch
- launch /bin/offield_start_central_agent.bash (or something like that), add the parameter for the robotinos.

