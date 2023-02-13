Bots:
1. put batteries in all bots and MPS you want to use and start them
1. on each bot
    1. windows 0: `roscore`
    1. windows 1: `cd fawkes-robotino/bin`, 
                  `./fawkes m-base-full, m-skiller`
    1. windows 2: `roslaunch robotino_move_base robotino_move_base.launch`
1. localize all bots using RVIZ with: `xrun rviz rviz`

1. Refbox:
1. change all MPS in use from mockup to plc: `vim rcll-refbox/cfg/mps/carologistics_mps.yaml`
1. start Refbox
     1. windows 0: start frondend with: `npm run serve`
     1. windows 1: `roscore`
     1. windows 2: `cd rcll-refbox/bin`, 
                   `./rcll_normal_startup.bash`
1. connect to the frontend in your browser (currently: http://172.26.108.62:8080/)
1. on the top right, enter: localhost:1234
1. start game by entering team name and start the game
1. pause until the central agent is ready and continue with the production phase

Central-Agent:
1. windows 0: `roscore`
1. windows 1: `cd fawkes-robotino/bin`, 
               `./off_field_central_agent_start.bash 1 3` [example to start bot 1 and 3]