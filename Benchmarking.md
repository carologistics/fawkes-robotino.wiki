fawkes-robotino and the [RCLL RefBox](https://github.com/robocup-logistics/rcll-refbox) offer tools that can be helpful when a performance evaluation should be made.

### RefBox features
The RefBox comes along with a predefined set of benchmark games that are stored as _game-report_ documents in MongoDB.
They are available through the provided [dump file](https://github.com/robocup-logistics/rcll-refbox/blob/master/benchmarks/rcll100.gz). Scripts to help creating/dumping/restoring benchmark games are available in [etc/scripts/](https://github.com/robocup-logistics/rcll-refbox/tree/master/etc/scripts)).

Once your mongodb is set up with game-reports they may be used to restore the game setup they store as follows:
1. Make sure the RefBox is built with mongodb (pay attention when `make` is running)
2. Configure the RefBox to run with mongodb (see [cfg/mongodb/enable_mongodb.yaml](https://github.com/robocup-logistics/rcll-refbox/tree/master/cfg/mongodb/enable_mongodb.yaml))
3. Customize the randomization to your needs (see for example [a full restore of a game setup](https://github.com/robocup-logistics/rcll-refbox/tree/master/cfg/game/load_game.yaml))
    - Specify the game-report from which you want to load from (config option `game/load-from-report`). The predefined games from the dump are named `benchmark_i` where `1 <= i <= 100`
    - Specify the name under which the game is recorded (`game/store-to-report`). All relevant info to evaluate played games can be found in the game report that is stored when playing a game.

The RefBox also offers a script to automatically evaluate the games based on the stored game reports.  You can check it out [here](https://github.com/robocup-logistics/rcll-refbox/tree/master/etc/scripts/extract_game_report_data.yaml)

### fawkes-robotino features
#### Automatically Run Games without Manual Startup
fawkes-robotino contains a [simulation test script](https://github.com/carologistics/fawkes-robotino/blob/master/tests.d/cx-simtest.bash) that automatically starts the current agents and the refbox to run a full game.

There is also a script (**not in the master yet, contact @TarikViehmann if you cannot find it**) to automatically run multiple games from the refbox benchmark set in sequence with correctly configured refbox and a central agent skiller-simulator setup. The script is located [here](https://github.com/carologistics/fawkes-robotino/blob/common/labcegor21/etc/scripts/run_central_agent_benchmarks.bash).

#### Realistic Skiller Simulation
Consider using the execution-time-estimator lookup plugin to further enhance your benchmarks. It provides skill execution times via random lookup from a mongodb database. To populate such a database, a script is available that samples data from fitted gaussian mixtures over real execution times from our robot in 2019. You can find the script [here](https://github.com/carologistics/fawkes-robotino/blob/master/etc/scripts/rcll_lookup_estimator_from_data.bash).

Also make sure, that the execution-time-estimator plugin (and the mongodb plugin) is loaded.


This should provide a good starting point for running and evaluating automatic tests.