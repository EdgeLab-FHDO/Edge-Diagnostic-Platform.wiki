# Running Steps
1. Modify the configuration file (`/src/main/resources/Configuration.json`) of the platform to allow for running random Match-making. This means:
    - The required modules are:
        - `ConsoleModule` to interact with the platform
        - `UtilityModule` for being able to exit the execution.
        - `RESTModule` to receive and send information to clients and nodes.
        - `MatchMakingModule-Random` to perform the match-making
    - The required connections are:
        - Between the `ConsoleModule` input and the `.control` output in the `UtilityModule` to exit.
        - Between a `RESTModule` POST input and the `.out` output in the Match-making module to register clients.
        - Between another `RESTModule` POST input and the `.out` output in the Match-making module to register nodes.
        - Between another `RESTModule` POST input (parameterized to extract ID) and the `.out` output in the Match-making module to trigger the assignment process.
        - Between the `.in` input of the match-making module and a `RESTModule` GET output to provide the requesting client with the assigned node information.
2. Run the application
3. Register the node via a POST request.
4. Register the client via a POST request.
5. Send an assignment request from the client.
6. Fetch the connection information from the client with a GET request.


# Example

Like mentioned above, the first step is to configure the platform before running . Like mentioned [before](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app) , when defining the configuration file, there are two options possible. In this example, we will create a new file in `src/test/resources/Modules/MatchMaking/MatchMakingConfiguration.json`, so no arguments have to be passed when running. After following the steps, the configuration file would look like:

```json
{
  "modules": [
    {"type": "ConsoleModule", "name": "console"},
    {"type": "UtilityModule", "name": "util"},
    {
      "type" : "RESTModule",
      "name":  "rest",
      "port": 4567,
      "baseURL": "/rest",
      "POST" : [
        {"name" : "client","URL": "/client/register","command": "register_client $body","information":  []},
        {"name" : "node","URL": "/node/register","command": "register_node $body","information":  []},
        {"name" : "assign","URL": "/client/assign","command": "assign_client $id","information":  ["id"]}
      ],
      "GET" : [
        {"name": "clientGET", "URL": "/client/get_node/:client_id"}
      ]
    },
    {"type" :  "MatchMakingModule-Random", "name":  "mm"}
  ],

  "connections" : [
    {
      "in" : "console.in",
      "out" : "util.control",
      "commands" : {
        "exit" : "util exit"
      }
    },
    {
      "in" : "rest.client",
      "out" : "mm.out",
      "commands" : {
        "register_client $client_as_json_string" : "matchMaker register_client $client_as_json_string"
      }
    },
    {
      "in" : "rest.node",
      "out" : "mm.out",
      "commands" : {
        "register_node $node_as_json_string" : "matchMaker register_node $node_as_json_string"
      }
    },
    {
      "in" : "rest.assign",
      "out" : "mm.out",
      "commands" : {
        "assign_client $client_id" : "matchMaker assign_client $client_id"
      }
    },
    {
      "in" : "mm.in",
      "out" : "rest.clientGET",
      "commands" : {
        "give_node $client_id $node_json_body": "toGET resource $client_id $node_json_body"
      }
    }
  ]
}
```
Note that :
- A `MatchMakingModule-Random` is used for match-making
- All requests will be done via REST (exposed on port 4567)
- Registering clients should make a POST request to `/rest/client/register`
- Registering nodes should make a POST request to `/rest/node/register`
- Once a client is registered, it should make a POST request to `/rest/client/assign` and a GET request to `/rest/client/get_node/:client_id` (where `:client_id` will be specific to client) in order to get the information about the assigned node.


For this example let's assume we have an edge infrastructure consisting of three processing nodes:
Node Name | Located in | In port
---|---|---
node1 | 68.131.232.215 | 30968
node2 | 92.183.84.109 | 42589
node3 | 138.134.15.25 | 25545

We are also going to assume a client application with the id `client1`.

To simulate all the requests and to be able to take a look at the responses, like the client would do, we will be using [Postman API Client](https://www.postman.com/product/api-client/). The request that will be send are:

URI | Request Type | Purpose
--- | --- |---
`localhost:4567/rest/node/register` | POST | Node Registration (3X)
`localhost:4567/rest/client/register` | POST | Client Registration
`localhost:4567/rest/client/assign/client1` | POST | Assign Request
`localhost:4567/rest/client/get_node/client1` | GET | Get assigned node information

> For the requests, we will assume that the platform and the requests tool are in the same computer, in other words, we will make our request to `http://localhost`. If the platform is deployed else where, its IP address should be used.

To see the body definitions for the request for this type of match-making module, check [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Random-Match-Making-Module#nodes-and-clients)

Once all of that is defined, the next steps can be followed by running the platform, starting the server and the threads and simulating the requests:

![2HgnVqwEp5](https://user-images.githubusercontent.com/64461123/107761676-0f713c80-6d2c-11eb-8a1a-38e66dc7c64d.gif)

As we can see above:
- The platform was run using the custom path flag arguments to set the configuration file to `src/test/resources/Modules/MatchMaking/MatchMakingConfiguration.json`
- The match making process was a success, with the client getting assigned the `node2` and getting the needed information to connect to it.
- All the requests were made according to the paths set in the configuration file. They were also all made to `localhost` which should not be the case if the request tool and the platform are in different computers.

