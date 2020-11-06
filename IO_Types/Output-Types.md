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


- `restOut limit $TAG $CPU_LIMIT $PERIOD_US`: Limits the CPU usage of a node. To do this, creates a REST resource, that is later consumed by the [[limit BASH script|Limit-Script]] running in the node.
    - `$TAG`: is the ID of the node to limit (ideally any running instance of an application should have the edge node name as part of the command that was used to start it)

    - `$CPU_LIMIT`: Is the percentage of cores or cpus that the node will be limited too. E.g/ 0.5
    
    - `$PERIOD_US`: Based on how the CPU bandwidth is [limited](https://www.kernel.org/doc/Documentation/scheduler/sched-bwc.txt), this parameter allows to set the period (in microseconds) in which the tasks of the node to be limited will be executed. The quota is then calculated automatically having the period and cpu%. **This is an optional parameter, if not set, it will be set to `100000` by default**



# Scenario Editor
```json
{"type": "ScenarioEditor","name": $NAME}
```
# Scenario Dispatcher
```json
{"type": "ScenarioDispatcher","name": $NAME}
```
# AdvantEDGE Client
```json
{"type": "AdvantEdgeClient","name": $NAME,"port" : $ADVANT_EDGE_API_PORT}
```
# Match Making
```json
{"type": "MatchMaker","name": $NAME}
```
