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

# REST Input
To communicate with both clients (applications) and nodes, the platform provides a [[RESTful API|REST-API]] by having a simple REST server capability built in.

This input type refers to the incoming REST requests and using it in the configuration, allows the platform to act based on the incoming request and perform different operations. It also defines the port in which the REST server will be deployed. 

An input of this type is required for executing:
- Registration of both applications and nodes to the platform
- Match-making

To define it:
```json
{"type": "RestInput", "name" : $NAME, "port" : $REST_SERVER_PORT}
```

## Pre-defined commands

When the REST API of the platform is used for registration of applications and nodes and node assigning (Request are received), the commands this input gives to the system are predefined:

- `register_client $CLIENT_AS_JSON_STRING`
- `register_node $NODE_AS_JSON_STRING`
- `assign_client $CLIENT_ID`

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

In order to automatically create the REST resource, this input gives a pre-defined command (Intended to be connected to a [RestOutput](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#rest-output)): 

- `give_node $CLIENT_ID $NODE_ID` 

# Scenarios

An input of this type, allows to use a [[Scenario|Scenario-Definition]] as an input for the system. This is useful for declaring the different connections for the different events of the scenario in a clear way. 

An input of this type is required for executing:
- Scenario Execution

To define an input of this type:
```json
{"type": "Scenario", "name" : $SCENARIO_NAME}
```
In this case, the `name` field is filled with the scenario name declared in the scenario json file.