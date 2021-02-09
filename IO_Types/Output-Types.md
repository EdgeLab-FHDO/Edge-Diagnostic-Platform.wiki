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



