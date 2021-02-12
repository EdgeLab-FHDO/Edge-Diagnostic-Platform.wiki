# Naive Match-making Module

This is one of the [match-making modules](Match-Making-Modules) that the platform provides. This modules, performs match-making with a **naive algorithm**.

This means, that when a client asks for a node, it gets assigned the one that is closest to it.

To [configure](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#modules) a module of this type in the configuration file:

```json
{"type" : "MatchMakingModule-Naive", "name":  "$NAME"}
```
where
- `$NAME`: Is a custom name for the module given by the user.

> The name of the module given by the `name` parameter, will also determine the way to refer to inputs and outputs of this particular module (which have hardcoded names). So if an inputs is hardcoded as `.in`, in a module with name `example`, then to refer to that input: `example.in`

# Inputs and Outputs

It provides the following inputs :

<!-- - A `DebugInput`: This type of input is present in all modules, and serves for delivering debug messages from the internal functionalities of the platform. For more information see the [wiki page](Debug-Input). -->
- `MatchMakerInput`: Gives information about node assignments to be sent to the requesting applications.

and the following outputs:
- `MatchMakerOutput`:  Deals with client and node registering as well as node assignment.

Inputs and outputs modules are named in a hardcoded way. This is important to remember while configuring the platform to create the [connections](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#connections). In the case of this particular module, the IOs are named in the following way:

Type | Role | Hardcoded Name
---|---|---
`MatchMakerInput`| Input | `.in`
`MatchMakerOutput`| Output | `.out`

<!-- `DebugInput`| Input | `.debug` -->

## **Inputs**

In this section the input types that are included within this module and their functionalities are explained.

<!-- ### - `DebugInput` (hardcoded name: `.debug`)

As mentioned before, this type of input is common to all modules.
For information regarding the functionalities it provides and its predefined commands, see the [DebugInput](Debug-Input) page.

FOR EACH MODULE WILL READ DIFFERENT THINGS, STILL NOT DONE IN PLATFORM CODE -->

### - `MatchMakerInput` (hardcoded name: `.in`)

Once the node assignment was done, this input allows the platform to automatically create the REST resource that contains the connection information about the selected node, that the application will eventually consume.

#### **Predefined Commands**

In order to automatically create the REST resource, this input gives a pre-defined command (Intended to be connected to a [REST GET Output](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/REST-Module#--getoutput)): 

- `give_node $CLIENT_ID $NODE_DATA_JSON`: Where `$CLIENT_ID` corresponds to the client that was assigned and `$NODE_DATA_JSON` contains a JSON representation of a node, with all required information to connect to it.


## **Outputs**

In this section the output types that are included within this module and their functionalities are explained. Also, the commands use to drive them are shown and explained.

### - `MatchMakerOutput` (hardcoded name: `.out`)

This type of output is used for handling client (applications) and node registrations as well as performing the Match-making operation based on the defined algorithm (in this case, naive).

It provides the following functionalities:
- Client and Node registration for match making
- Match-making

#### **Driving Commands**

In order to drive an output of this type, the following commands need to be used:

- `matchMaker register_client $CLIENT_AS_JSON_STRING`: Creates a client based on its JSON representation and registers it for match making. Normally comes straight from a [POST Input](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/REST-Module#--postinput), where the JSON was sent by the client as body of the request.

- `matchMaker register_node $NODE_AS_JSON_STRING`: Creates a node based on its JSON representation and registers it as available for match making. Normally comes straight from a [POST Input](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/REST-Module#--postinput), where the JSON was sent by the node as body of the request. 

- `matchMaker disconnect_client $CLIENT_AS_JSON_STRING`: Allows to remove a registered client given its JSON representation

- `matchMaker assign_client $CLIENT_ID`: Perform match-making on the client given by `$CLIENT_ID`, selecting a node from the available registered node list. The match-making process is done according to a naive algorithm based on location. 

# Nodes and Clients

To perform Match-making using this module, the following information should be contained in the bodies of nodes and clients (json strings):

Nodes:

Field | Type | Example
---|---|---
id | String |  `"node_1"`
ipAddress | String  | `"172.10.0.111:10800"`
connected | boolean  | `true`
resource | Number | 100
totalResource | Number | 200
network | Number| 100
totalNetwork | Number| 200
location | Number| 55

> In nodes, `resource` and `network` represent currently available computational resources and network bandwidth. `totalResource` and `totalNetwork` represent how much of each the node has (including non available)

Clients:

Field | Type  | Example
---|---|---
id | String |  `"client_1"`
reqNetwork | Number | 40
reqResource | Number | 20
location | Number | 30

> In clients, reqNetwork and reqResource represent the required bandwidth and computation resources of the client to run.

# Example of usage

To understand the use of this module a step-by-step, the example in the [Running Random Match Making Example](Running-Random-Match-Making) page is a good basis. 

However, is important to remember that nodes and clients need to pass additional information to a module of this type (naive) than to a random match-making module. This means the requests will be different than the ones in the example.

Also, don't forget to change the module type in the configuration file to use a 
```json
{"type" : "MatchMakingModule-Naive", "name":  "$NAME"}
```

