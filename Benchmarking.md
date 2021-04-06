fawkes-robotino and the [RCLL RefBox](https://github.com/robocup-logistics/rcll-refbox) offer tools that can be helpful when a performance evaluation should be made.

### RefBox features
**Disclaimer:** Some features are not in the master yet, contact [@TarikViehmann](https://github.com/TarikViehmann) if you have troubles finding/using them

The RefBox comes along with a predefined set of benchmark games that are stored as _game-report_ documents in MongoDB.
They are available through the provided [dump file](https://github.com/robocup-logistics/rcll-refbox/blob/tviehmann/benchmark-reports/benchmarks/rcll100.gz). Scripts to help creating/dumping/restoring benchmark games are available in [etc/scripts/](https://github.com/robocup-logistics/rcll-refbox/tree/tviehmann/benchmark-reports/etc/scripts)).

Once your mongodb is set up with game-reports they may be used to restore the game setup they store as follows:
1. Make sure the RefBox is built with mongodb (pay attention when `make` is running)
2. set `mongodb/enable` to `true` in the config [cfg/config.yaml](https://github.com/robocup-logistics/rcll-refbox/blob/master/cfg/config.yaml)
3. Customize the randomization to your needs (see the [available options](https://github.com/robocup-logistics/rcll-refbox/blob/756c3181341a455119ca70d6537388397d4986a7/cfg/config.yaml#L159-L180))
4. Specify the game-report from which you want to load from (`game/load-from-report`). The predefined games from the dump are named `benchmark_i` where `1 <= i <= 100`
5. Specify the name under which the game is recorded (`game/store-to-report`). All relevant info to evaluate played games can be found in the game report that is stored when playing a game.

**Not available yet** The RefBox also offers a script to automatically evaluate the games based on the stored game reports. TODO

### fawkes-robotino features
fawkes-robotino contains a [simulation test script](https://github.com/carologistics/fawkes-robotino/blob/master/tests.d/cx-simtest.bash) that automatically starts the current agents and the refbox to run a full game.

This should provide a good starting point for running and evaluating automatic tests.