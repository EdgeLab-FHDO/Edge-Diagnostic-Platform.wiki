In this section the input types that can be defined in the platform's configuration and their functionalities are explained.

# Console Input

Using an input of this type, allows the platform to read commands from the standard input in the machine (terminal).

An input of this type is required for:
- Starting other input's threads
- Starting the REST server
- Exiting the platform
- Interaction with AdvantEDGE
- Node Resource Control
- Scenario Creation, Editing and Execution

To define an input of this type:
```json
{"type": "ConsoleInput", "name" : $NAME}
```
> Like explained before, its recommended to name at least one ConsoleInput instance `console_in`.

# Generic POST
To communicate with both clients (applications) and nodes, the platform provides a [RESTful API](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/REST-API) by having a simple REST server capability built in. However, this is entirely configurable and custom routes can be specified to tailor the API to the use case of the platform

This input type refers to the incoming POST requests and using it in the configuration, allows the platform to act based on the incoming request and perform different operations. It also defines the port in which the REST server will be deployed. 

It works by processing the request body and has two different configurations depending on what will be sent to the platform when read. It can be configured to pass the entire JSON request body or to extract values of fields inside the body to pass them to the platform

An input of this type is required for executing:
- Registration of both applications and nodes to the platform
- Match-making

To define it:
```json
{"type": "GenericPOST","name": $NAME,"address": "$ADDRESS","port": $REST_SERVER_PORT,
          "command" :  $COMMAND,
          "information": $INFORMATION,
          "@IOType" : "CustomCommand"
}
```
The information shown in the definition is:
- `$NAME`: Name of the input (Used for connections)
- `$ADDRESS`: URL where the POST Handler will listen for requests
- `$REST_SERVER_PORT`: Port where the REST Server will be deployed.
  
    > In all `GenericPOST` inputs as well as `GenericGET` outputs the port number should be the same

- `$COMMAND` and `$INFORMATION`: `$COMMAND` refers to the command that this input will send to the platform when read. `$INFORMATION` specifies which information (field values) to look for in the body to extract. Depending on the desired behavior, the definitions change. This is clearly explained in [[this page|Configuring-REST-Input]]

> Finally `"@IOType" : "CustomCommand"` should always be present as it allows the platform to distinguish these kinds of configurable input from the "normal" type where the command is fixed

## Pre-defined commands

As this is a customizable input, the commands are defined together with the input itself, therefore it has no predefined commands

These commands are important to have in mind while defining connections with an input of this type.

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