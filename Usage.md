to execute fawkes, navigate to the bin directory and simply start the application:
```bash
cd ~/fawkes-robotino/bin
./fawkes
```
This starts fawkes without any plugins. To load plugins at runtime, use the ffplugin tool. To see how it works, run:
```bash
./ffplugin -h
```
fawkes can also load plugins directly on startup, check it's usage via:
```bash
./fawkes -h
```
As we typically need to start quite a few plugins, we can make use of meta plugins to maintain lists of plugins that should be started together.
Meta plugins are defined via yaml configuration files (located in `~/fawkes-robotino/cfg/conf.d/`), check out [meta_plugins_base.yaml](https://github.com/carologistics/fawkes-robotino/blob/master/cfg/conf.d/meta_plugins_base.yaml) for an example.

### Configuration
Many plugins can be configured through yaml files. Fawkes first loads a base set of configurations, namely the files `cfg/config.yaml` as well as all files in `cfg/conf.d/`. Then it searches for host-specific configurations (in `cfg/host_<hostname>.d/`) to override general configurations with those specific to an individual host. Typically those host-specific configurations concern IP addresses and hardware-dependent values.

### Webview
Fawkes has a webview plugin that, if loaded, allows to inspect and modify fawkes through a browser.
The frontend can be reached via `<hostname>:8088`, unless configured otherwise.
In our setup, all webviews of robots are reachable on port 8088, the webview of the central agent is running on port 8091.

### Skiller
The skiller is the core component of fawkes. It allows users to define behavior patterns through hybrid state machines in the lua language.
Skills are defined in `src/lua/skills/robotino/`.
To run a skill, make sure fawkes is running and the skiller plugin is loaded.
Then use the skillet tool to send skill commands to fawkes, e.g., to run the d
 skill:
```bash
./skillet "moveto{x=2,y=3}"
```