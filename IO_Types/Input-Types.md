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

