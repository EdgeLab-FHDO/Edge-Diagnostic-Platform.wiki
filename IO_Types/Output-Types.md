# Scenario Editor
This type of output is used for creating and modifying [[Scenarios|Scenario-Definition]].

It provides the following functionalities:
- Create a Scenario from scratch
- Add and delete Events from a Scenario
- Load existing Scenarios from a JSON file and editing them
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
- `editor toFile $PATH`: Saves a scenario to a JSON file in `$PATH`. The name of the file will be the scenario name, so the `$PATH` should be to a folder. The file will have the format defined in the [[Scenario Definition|Scenario|Definition]]
- `editor fromFile $PATH`: Alternative to creating an Scenario from zero to start editing, this command imports a Scenario JSON file from `$PATH` and creates an Scenario based on it. This scenario can then be edited and later saved again.

# Match Making

One of the main functionalities of the system is to perform match making (assignment of a node to an application by request).

This is done with a `MatchMaker` which is both an [input](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Input-Types#match-making) and an output for the platform, and needs to be the same instance (same name).

In this case, using the output role of the MatchMaker allows to handle client (applications) and node registrations as well as performing the Matchmaking operation based on a defined algorithm

It provides the following functionalities:
- Client and Node registration for match making
- Match-making

To add it in the configuration file:
```json
{"type": "MatchMaker-$TYPE","name": $NAME}
```
Where the `$TYPE` parameter determines the algorithm to be used for the match-making.See the [[Running Match Making|Running-Match-making]] section for a list of all supported types.

If no `$TYPE` is specified, the algorithm will random assigning by default (`MatchMaker-Random`)
## Commands

In a normal use case, these commands will be triggered by an input of type [GenericPOST](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Input-Types#generic-post), although they can also be triggered by any other input.

In order to drive an output of this type, the following commands are used:

- `matchMaker register_client $CLIENT_AS_JSON_STRING`: Creates a client based on its [JSON representation](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/REST-API#client-registration) and registers it for match making. Normally comes straight from a GenericPOST, where the JSON was sent by the client as body of the request.

- `matchMaker register_node $NODE_AS_JSON_STRING`: Creates a node based on its [JSON representation](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/REST-API#node-registration) and registers it as available for match making. Normally comes straight from a GenericPOST, where the JSON was sent by the node as body of the request. 

- `matchMaker assign_client $CLIENT_ID`: Perform match-making on the client given by `$CLIENT_ID`, selecting a node from the available registered node list. The match-making process is done according to a previously defined algorithm. 



