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
- `util runRunner $RUNNER_NAME` **See note below**: Starts a [runner](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Basics#runner) related to one of the inputs (~~different for the main thread that is started automatically for `console_in`~~). To know the `$RUNNER_NAME`, just add "Runner_" to the name of the input. 
    - For example, the runner equivalent to an input 
        ```json
        {"type": "MatchMaker-Random","name": "match_m"},
        ```
        would be `Runner_match_m`
    - A special case of this command is `util runRunner RestServer`, which starts the platform's REST server 
> As of right now, the platform performs an "autostart" for all declared inputs, this means all runners are started automatically so the `runRunner` command, although valid, is not required,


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

# Generic GET

This type of output is used for creating REST resources as response to certain actions or requests. The resources are then to be consumed by an application or node via a GET request. 

As it name indicates, it represent generic GET routes that can me customized regarding URL. This customization includes the creation of routes that handle named parameters in the path (for example parameter `name` in `/hello/:name`).

It provides the following functionalities:
- Creation of REST Resources to be consumed by GET requests (Both normal request and with path parameters)

To add it in the configuration file:
```json
{"type": "GenericGET","name": $NAME, "address": $ADDRESS ,"port": $REST_SERVER_PORT},
```

Here:

- `$NAME` is the name of the output (Used for connections)
- `$ADDRESS` is the URL where the GET request can consume the resource generated
- `$REST_SERVER_PORT` is the port where the REST Server will be deployed.
  
    > In all `GenericPOST` inputs as well as `GenericGET` outputs the port number should be the same

## Commands

In order to drive an output of this type, the following commands need to be used:

- `toGET resource [$PARAMETER] $BODY`: Creates a REST resource that can be consumed in the defined path
  - `$BODY` is what the resource contains (Body of the get request). Is normally a JSON body
  - `$PARAMETER` this is only to be used, if the `GenericGET` output is defined with a parameterized path (e.g. `/hello/:name`). If that is the case, a value for the defined parameter should be passed together with the body. This is for example the case, when executing MatchMaking. For more information see [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Running-Match-making)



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

# Scenario Dispatcher

This type of output is used for loading and executing (including running, pausing and stopping) [[Scenarios|Scenario-Definition]]..

It provides the following functionalities:
- Loading a Scenario from a JSON file
- Running a loaded Scenario
- Pausing a running Scenario
- Resuming a paused Scenario
- Stopping an Scenario's execution

To add it in the configuration file:
```json
{"type": "ScenarioDispatcher","name": $NAME}
```
## Commands

In order to drive an output of this type, the following commands need to be used:

- `dispatcher fromFile $PATH`: Loads an Scenario JSON file from `$PATH`.

- `dispatcher run [-d (-r|-a) $START_TIME]`: Runs the loaded Scenario. 
    - If the command is only `dispatcher run` the scenario is run right away.
    - If the `-d` flag is used, a delayed `$START_TIME` can be given using either the `-r` flag for a relative time or `-a` flag for an absolute time input (Milliseconds since UNIX epoch).

- `dispatcher pause`: Pauses the running Scenario. The paused scenario can only continue when the resume command is passed.

- `dispatcher resume`: Resumes a paused Scenario. If called on a non paused Scenario, it will have no effect.

- `dispatcher stop`: Stops a running scenario, in the sense that all events that haven't being executed yet, will not be executed ever. Cannot stop paused Scenarios

# AdvantEDGE Client

This type of output is used for interaction with [AdvantEDGE](https://github.com/InterDigitalInc/AdvantEDGE/wiki).

AdvantEDGE is a controller software that emulates an edge infrastructure and network environment and provides a platform to deploy and test Edge applications in the form of *AdvantEDGE Scenarios* while also allowing to simulate many constraints including network characteristics. For more information, refer to [AdvantEDGE Documentation](https://github.com/InterDigitalInc/AdvantEDGE/wiki/platform-concepts)

It provides the following functionalities:
- AdvantEDGE Scenario creation
- AdvantEDGE Scenario deployment
- AdvantEDGE Scenario termination
- AdvantEDGE Scenario network characteristics definition (latency, jitter, throughput and packet loss)

AdvantEDGE is a REST-ful service and thus, when deployed, exposes [REST APIs](https://github.com/InterDigitalInc/AdvantEDGE/wiki/API-Documentation) to allow external connection. The platform uses this API, which although by default  is exposed on port 80 & 443 of the node where AdvantEDGE is deployed, can be exposed in any port, therefore requiring a port definition in the configuration as well as the nodes address.

To add it in the configuration file:
```json
{"type": "AdvantEdgeClient","name": $NAME, "address" : $ADVANT_EDGE_IP_ADDRESS,"port" : $ADVANT_EDGE_API_PORT}
```
## Commands

In order to drive an output of this type, the following commands need to be used:

- `advantEdge create $SCENARIO_NAME $SCENARIO_PATH`: Reads an AdvantEDGE Scenario from a JSON or YAML file located in `$PATH`. It then assigns it a `$SCENARIO_NAME` and sends it as a POST request to AdvantEDGE's API where the scenario is added to the platform scenario store.

- `advantEdge deploy $SCENARIO_NAME`: Deploys an Scenario (that should be in the scenario store first). It does so by creating a sandbox in the AdvantEDGE environment and deploying the scenario inside. The sandbox's name is given by `sandbox-$SCENARIO_NAME`, so for a scenario called `dummy`, the sandbox name will be `sandbox-dummy`

- `advantEdge terminate $SANDBOX_NAME` Terminates the scenario currently deployed on the sandbox with name `$SANDBOX_NAME` in AdvantEDGE.

- `advantEdge networkUpdate $SANDBOX_NAME, $ELEMENT_NAME $ELEMENT_TYPE $THROUGHPUT_DL $THROUGHPUT_UL $LATENCY $LATENCY_VARIATION $PACKET_LOSS`: Perform an update of the network characteristics of a certain element in a deployment (sandbox)
    - `$SANDBOX_NAME`: Name of the sandbox where the scenario is deployed
    - `$ELEMENT_NAME`: name of the element in the simulated network to which the network characteristic update will be applied.
    - `$ELEMENT_TYPE`: Type of element. Can be one of the following: SCENARIO, OPERATOR, OPERATOR-CELLULAR, ZONE, POA, POA-CELLULAR, EDGE, FOG, UE, DC, UE-APP, EDGE-APP, CLOUD-APP
    - The rest of the parameters of the command are the network characteristics. They are clearly defined [here](https://github.com/InterDigitalInc/AdvantEDGE/wiki/platform-concepts#network-characteristics)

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

# Node Limiter

A node limiter provides the platform with the functionality of limiting a node's CPU. It is also both an [input](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Input-Types#node-limiter) and an output for the platform, and needs to be the same instance (same name).

In its role of output is used for creating the limits that are eventually send to the machine(s). To see in detail how to use it see this [tutorial](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Running-Node-Resource-Limit)

It provides the following functionalities:
- Limiting node's CPU resources

To add it in the configuration file:
```json
{"type":  "NodeResourceLimiter", "name": $NAME}
```
## Commands

In order to drive an output of this type, the following commands need to be used:

- `limit cores $TAG $CPU_LIMIT [$PERIOD_US]`: Creates the limits of CPU usage of a node.
    - `$TAG`: is the ID of the node to limit (ideally any running instance of an application should have the edge node name as part of the command that was used to start it)

    - `$CPU_LIMIT`: Is the percentage of cores or CPUs that the node will be limited to. E.g/ 0.5

    - `$PERIOD_US`: Based on how the CPU bandwidth is [limited](https://www.kernel.org/doc/Documentation/scheduler/sched-bwc.txt), this parameter allows to set the period (in microseconds) in which the tasks of the node to be limited will be executed. The quota is then calculated automatically having the period and cpu%. **This is an optional parameter, if not set, it will be set to `100000` by default**

# SSH Client
This type of output is used for interacting with remote UNIX terminals (BASH) via SSH.

It provides the following functionalities:
- Execute commands in a remote machine
- Send files to a remote machine via [SCP](https://en.wikipedia.org/wiki/Secure_copy_protocol)

To add it in the configuration file:
```json
{"type": "SSHClient","name": $NAME}
```
## Commands

In order to drive an output of this type, the following commands need to be used:

- `ssh setup $HOST $PORT $USERNAME $PASSWORD`: When receiving this command, an SSH client will be set up with the information where:
    - `$HOST`: Is the remote machine's IP address
    - `$PORT`: Is the port enabled for SSH in the target machine (Normally 22)
    - `USERNAME`: Is the username under which to access the remote machine
    - `$PASSWORD`: Is the password related to the username above (For access and sudo operations)

- `ssh execute (-b|-f) $COMMAND`: Executes the command in the remote machine. The client has to be setup first (with the `setup` command) otherwise an exception will occur.

    - After execute the display parameter flag should be used. Using the `-b` flag makes the command run in the background in the target machine and produces no output or waiting in the platform. `-f` flag does the opposite, executing the command, waiting for it to be finished and printing the output from the remote terminal into the console where the platform is executing.
    - `$COMMAND`: Is the command to be executed. It can include spaces, be a `sudo` command and should always go in the last position.

- `ssh sendFile $FROM $TO`: Sends a file to the remote machine. he client has to be setup first (with the `setup` command) otherwise an exception will occur.
    - `$FROM`: Indicates the path in the local machine where the file is located
    - `$TO`: Indicates the path in the remote machine where the file will be copied

# File Output
This type of output is used for creating a file.

It provides the following functionalities:
- Creating a file with a desired encoding and content.
- Appending content to an existing file

To add it in the configuration file:
```json
{"type": "FileOutput","name": $NAME}
```
## Commands

In order to drive an output of this type, the following commands need to be used:

- `file_out encoding $ENCODING_NAME`: Sets the encoding of the file creator to an specific one given by `$ENCODING`. This parameter should be the canonical name (as defined for java.nio API) or an alias of one of the [supported encodings](https://docs.oracle.com/en/java/javase/12/intl/supported-encodings.html#GUID-187BA718-195F-4C39-B0D5-F3FDF02C7205). If this command is not used, the `FileOutput` will have UTF-8 encoding by default.

- `file_out create $PATH $CONTENT`: Creates (or overwrites if existing) a file.
    - `$PATH`: Is the path where the file will be created (including filename and extension)
    - `$CONTENT`: Is the content to put on the file. It can include spaces and special characters and should always be last in the command

- `file_out append $PATH $CONTENT`: Similar to the `create` command but appends to a file instead of overwriting. (If no file exists, still will create one)


