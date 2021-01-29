# Match Making
One of the main functionalities of the system is to perform match making (assignment of a node to an application by request).

This is done with a `MatchMaker` which is both an input and an [[output|Output-Types]] for the platform, and needs to be the same instance (same name).

In this case, using the input role of the MatchMaker, allows the platform to automatically create the REST resource that contains the connection information about the selected node, that the application will eventually consume.

An input of this type is required for executing:
- Match-making

To define it:
```json
{"type": "MatchMaker-$TYPE", "name" : $NAME}
```

Where the `$TYPE` parameter determines the algorithm to be used for the match-making. See the [[Running Match Making|Running-Match-making]] section for a list of all supported types.

If no `$TYPE` is specified, the algorithm will random assigning by default (`MatchMaker-Random`)
## Pre-defined commands

In order to automatically create the REST resource, this input gives a pre-defined command (Intended to be connected to a [GenericGET](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#generic-get)): 

- `give_node $CLIENT_ID $NODE_ID` 

# Node Limiter

A node limiter provides the platform with the functionality of limiting a node's CPU. It is both an [output](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#node-limiter) and an input for the platform, and needs to be the same instance (same name).

In its role of input is used for sending the created limits to a [`GenericGET`](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#generic-get) output. This in order to create the resource that is to be consumed by the [limit script](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Limit-Script) running in the node. To see in detail how to use it see this [tutorial](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Running-Node-Resource-Limit)

It provides the following functionalities:
- Limiting node's CPU resources

To add it in the configuration file:
```json
{"type":  "NodeResourceLimiter", "name": $NAME}
```

## Pre-defined commands

In order to automatically create the REST resource, this input gives a pre-defined command (Intended to be connected to a [GenericGET](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#generic-get)): 

- `set_limits $LIMITS` where `$LIMITS` is a json body containing the information required by the limit script

# Scenarios

An input of this type, allows to use a [[Scenario|Scenario-Definition]] as an input for the system. This is useful for declaring the different connections for the different events of the scenario in a clear way. 

An input of this type is required for executing:
- Scenario Execution

To define an input of this type:
```json
{"type": "Scenario", "name" : $SCENARIO_NAME}
```
In this case, the `name` field is filled with the scenario name declared in the scenario json file.