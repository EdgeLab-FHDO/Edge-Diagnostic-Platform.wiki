In this section the output types that can be defined in the platform's configuration and their functionalities are explained. Also, the commands use to drive them are shown and explained.

# Master Utility
This type of output is used for triggering internal actions within the platform.

It provides the following functionalities:
- Exit the platform
- Start the REST server
- Start an input thread

In order to define it, the format is the following:
```json
{"type": "MasterUtility","name": $NAME}
```
## Commands

In order to drive an output of this type, the following commands need to be used:

- `util exit`: Stops all running threads and exits the platform safely
- `util runRunner $RUNNER_NAME`: Starts a thread related to one of the inputs allowing the platform to read from that input (different for the main thread that is started automatically for `console_in`). To know the `$RUNNER_NAME`, just add "Runner_" to the name of the input. 
    - For example, the runner equivalent to an input 
        ```json
        {"type": "RestInput", "name" : "rest_in", "port" : 4567}
        ```
        would be `Runner_rest_in`
    - A special case of this command is `util runRunner RestServer`, which starts the platform's REST server (Independently from `RestInput` declared inputs)

# Console Output
This type of output is used for printing in the machine's standard output (Terminal).

It provides the following functionalities:
- Printing to console

To add it in the configuration file:
```json
{"type": "ConsoleOutput","name": $NAME}
```
## Commands

In order to drive an output of this type, the following commands need to be used:

- `console $PARAMETER`: When receiving this command, the output will print whatever is in `$PARAMETER` to the standard output

# REST Output

This type of output is used for creating REST resources as response to certain actions or requests. The resources are then consumed by the application or node via a GET request.

It provides the following functionalities:
- Node Resource Control
- Match-making Node Assignment

To add it in the configuration file:
```json
{"type": "RestOutput","name": $NAME}
```
## Commands

In order to drive an output of this type, the following commands need to be used:

- `restOut sendNode $CLIENT_ID $NODE_ID`: Creates a REST resource with the connection information about a selected node, that is later consumed by the application that requested a node. Is normally triggered by an input of type `MatchMaker`.
    - `$CLIENT_ID`: ID of the client, sent when the client registered.

    - `$NODE_ID`: ID of the node assigned to the client.


- `restOut limit $TAG $CPU_LIMIT [$PERIOD_US]`: Limits the CPU usage of a node. To do this, creates a REST resource, that is later consumed by the [[limit BASH script|Limit-Script]] running in the node.
    - `$TAG`: is the ID of the node to limit (ideally any running instance of an application should have the edge node name as part of the command that was used to start it)

    - `$CPU_LIMIT`: Is the percentage of cores or cpus that the node will be limited to. E.g/ 0.5

    - `$PERIOD_US`: Based on how the CPU bandwidth is [limited](https://www.kernel.org/doc/Documentation/scheduler/sched-bwc.txt), this parameter allows to set the period (in microseconds) in which the tasks of the node to be limited will be executed. The quota is then calculated automatically having the period and cpu%. **This is an optional parameter, if not set, it will be set to `100000` by default**



# Scenario Editor
This type of output is used for creating and modifying [[Scenarios|Scenario-Definition]].

It provides the following functionalities:
- Create a Scenario from scratch
- Add and delete Events from a Scenario
- Load exisiting Scenarios from a JSON file and editting them
- Saving Scenarios to a JSON file

To add it in the configuration file:
```json
{"type": "ScenarioEditor","name": $NAME}
```
## Commands

In order to drive an output of this type, the following commands need to be used:

- `editor create $SCENARIO_NAME`: Creates an empty scenario with `$SCENARIO_NAME` as name.
- `editor addEvent $EVENT_NAME $EXECUTION_TIME`: Adds an event to an already created scenario. The event description (See [[here|Scenario-Definition]]) requires: 
    - `$EVENT_NAME`: Command that the event will execute
    - `$EXECUTION_TIME`: Time point in which the event will be executed.
- `editor deleteEvent`: Deletes the last event added to an existing Scenario.
- `editor toFile $PATH`: Saves a scenario to a JSON file in `$PATH`. The file will have the format defined in the [[Scenario Definition|Scenario|Definition]]
- `editor fromFile $PATH`: Alternative to creating an Scenario from zero to start editing, this command imports a Scenario JSON file from `$PATH` and creates an Scenario based on it. This scenario can then be editted and leter saved again.

# Scenario Dispatcher

This type of output is used for loading and executing (including running, pausing and stopping) [[Scenarios|Scenario-Definition]]..

It provides the following functionalities:
- Loading a Scenario from a JSON file
- Running a loaded Scenario
- Pausing a running Scenario
- Resuming a paused Scenario
- Stopping an Scenario's exection

To add it in the configuration file:
```json
{"type": "ScenarioDispatcher","name": $NAME}
```
## Commands

In order to drive an output of this type, the following commands need to be used:

- `dispatcher fromFile $PATH`: Loads an Scenario JSON file from `$PATH`.

- `dispatcher run [-d (-r|-a) $START_TIME]`: Runs the loaded Scenario. 
    - If the command is only `dispatcher run` the scenario is run right away.
    - If the `-d` flag is used, a delayed `$START_TIME` can be given using either the `-r` flag for a relative time or `-a` flag for an absolute time input (Milliseconds since UNIX epoch).

- `dispatcher pause`: Pauses the running Scenario. The paused scenario can only continue when the resume command is passed.

- `dispatcher resume`: Resumes a paused Scenario. If called on a non paused Scenario, it will have no effect.

- `dispatcher stop`: Stops a running scenario, in the sense that all events that havent being executed yet, will not be executed ever. Cannot stop paused Scenarios


# AdvantEDGE Client
```json
{"type": "AdvantEdgeClient","name": $NAME,"port" : $ADVANT_EDGE_API_PORT}
```
# Match Making
```json
{"type": "MatchMaker","name": $NAME}
```
