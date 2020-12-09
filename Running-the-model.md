There are three basic approaches the running the model, each defined by one of the simulation options under the package `sim`. As an overview:

* `SimpleDrivers` - run a single instance of the simulation in "headless" mode. Good for debugging.
* `SimpleDriversWithUI` - run a single instance of the simulation with a user interface - that is, including a control panel and a window with the environment and agents visualised in real time. Good for demonstration, outreach.
* `BulkRun` - a very simple approach to running SimpleDrivers multiple times. The current implementation generates a Latin Hypercube to better optimise the exploration of the parameter space. The model exports the simulation results for the range of defined parameters.

Consider that any of these approaches may take up quite a lot of memory, and depending on your environment, you may need to pass a specific flag to increase the memory your computer is dedicating to running the code (e.g. -Xms4G).

To be continued!