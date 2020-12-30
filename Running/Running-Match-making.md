Match-making and in a more general way (edge) resource allocation is one of the platform's main functionalities. Summarized, its the task of assigning the "best" node to a certain application based on different criteria (can include performance, resources available, latency, etc.)

To understand the theoretical background behind the Match-Making process, refer to the [[Basics]] section. 

The different types of Match-making algorithms as well as instructions on how to perform match-making on the platform and an example are shown below.

# Match-Making algorithms

The platform currently supports the following Match-making algorithms:
- Random: Select a random node from the available ones. To define it in the configuration file:

    ```json
    {"type": "MatchMaker-Random","name": $NAME}
    ```

# Running Steps
1. Define the configuration of the platform in the `/src/main/resources/Configuration.json` file or create a new file somewhere else:

    - For Match-making Its required to have the following I/O definitions:
        - Input of type `ConsoleInput` called `console_in` 
        - 3 different `GenericPOST` inputs for handling client and node registrations and assignment requests, as well as defining the port for the REST server.
        - `MatchMaker` input and output with the same name (same instance). It can be of any of the supported types (see above).
        - `GenericGET` output
        - `MasterUtility` output, to be able to exit the app and run the REST server and the input threads.

    - The connections needed are:
        - Between the `ConsoleInput` and the `MasterUtility` to start the different threads needed (REST server, `GenericPOST` and `MatchMaker`)
        - Between the different `GenericPOST` and the `MatchMaker` instance to handle all requests
        - Between the `MatchMaker` and the `GenericGET` to be able to deliver the connection information to the client.
2. Run the application
3. ~~Start the REST server~~ **(See Note)**
4. ~~Start the threads for the `GenericPOST` and `MatchMaker` inputs~~ **(See Note)**
5. Register the node via a POST request (Check the REST API [[specification|REST-API]]).
6. Register the client via a POST request (Check the REST API [[specification|REST-API]])
7. Send an assignment request from the client (Check the REST API [[specification|REST-API]])
8. Fetch the connection information from the client with a GET request (Check the REST API [[specification|REST-API]])

> As of right now, the platform performs an "autostart" for all declared inputs, so steps 3. and 4. can be safely skipped


# Example

Like mentioned above, the first step is to configure the platform before running . Like mentioned [before] , when defining the configuration file, there are two options possible. In this example, we will simply rewrite the `/src/main/resources/Configuration.json` file, so no arguments have to be passed when running. After following the steps, the configuration file would look like:

```json
{
  "ioData": {
    "inputs": [
      {"type": "ConsoleInput","name": "console_in"},
      {"type": "MatchMaker-Random","name": "match_m"},
      {"type": "GenericPOST","name": "client_in_rest","address": "/client/register","port": 4567,
        "command" :  "register_client $body",
        "information": [],
        "@IOType" : "CustomCommand"
      },
      {"type": "GenericPOST","name": "node_in_rest","address": "/node/register","port": 4567,
        "command" :  "register_node $body",
        "information": [],
        "@IOType" : "CustomCommand"
      },
      {"type": "GenericPOST","name": "assignment_rest","address": "/client/assign","port": 4567,
        "command" :  "assign_client $id",
        "information": ["id"],
        "@IOType" : "CustomCommand"
      }

    ],
    "outputs": [
      {"type": "ConsoleOutput","name": "console_out"},
      {"type": "GenericGET","name": "get_output", "address": "/client/get_node/:client_id","port": 4567},
      {"type": "MasterUtility","name": "util"},
      {"type": "MatchMaker-Random","name": "match_m"}
    ]
  },
  "connections" : [
    {
      "in" : "console_in",
      "out" : "util",
      "commands" : {
        "exit" : "util exit",
        "start_rest_server" : "util runRunner RestServer",
        "start_runner $runner_name" : "util runRunner $runner_name"
      }
    },
    {
      "in" : "client_in_rest",
      "out" : "match_m",
      "commands" : {
        "register_client $client_as_json_string" : "matchMaker register_client $client_as_json_string"
      }
    },
    {
      "in" : "node_in_rest",
      "out" : "match_m",
      "commands" : {
        "register_node $node_as_json_string" : "matchMaker register_node $node_as_json_string"
      }
    },
    {
      "in" : "assignment_rest",
      "out" : "match_m",
      "commands" : {
        "assign_client $client_id" : "matchMaker assign_client $client_id"
      }
    },
    {
      "in" : "match_m",
      "out" : "get_output",
      "commands" : {
        "give_node $client_id $node_json_body": "toGET resource $client_id $node_json_body"
      }
    }
  ]
}
```
Note that :
- A `MatchMaker` of type `Random` is selected
- The rest server is opened on the local port `4567` 
- In here both the predefined commands in the [[inputs|Input-Types]] and the control commands in the [[outputs|Output-Types]] are taken into account


For this example let's assume we have an edge infrastructure consisting of three processing nodes:
Node Name | Located in | In port
---|---|---
node1 | 68.131.232.215 | 30968
node2 | 92.183.84.109 | 42589
node3 | 138.134.15.25 | 25545

We are also going to assume a client application with the id `client1`.

To simulate all the requests and to be able to take a look at the responses, like the client would do, we will be using [Postman API Client](https://www.postman.com/product/api-client/). Following the [[API Specification|REST-API]] the request that will be send are:

URI | Request Type | Purpose
--- | --- |---
`localhost:4567/node/register` | POST | Node Registration (3X)
`localhost:4567/client/register` | POST | Client Registration
`localhost:4567/client/assign/client1` | POST | Assign Request
`localhost:4567/client/get_node/client1` | GET | Get assigned node information

To see the body definitions for the request, again, check the [[API Specification|REST-API]].

Once all of that is defined, the next steps can be followed by running the platform, starting the server and the threads and simulating the requests:

![match_m](https://user-images.githubusercontent.com/64461123/103353345-e3b23400-4aa8-11eb-929c-0463108c784e.gif)


As we can see above:
<!-- - The rest server is started with the command `start_rest_server` that was defined in the configuration file.

- The input threads are started with `startRunner Runner_rest_in` and `startRunner Runner_match_m`, this is also defined in the configuration file and the runner names, follow the specification explained [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#master-utility) -->

- The match making process was a success, with the client getting assigned the `node2` and getting the needed information to connect to it.

