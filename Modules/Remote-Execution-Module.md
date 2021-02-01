# Remote Execution Module

This module provides the platform with the functionality of client and node lifecycle management, by allowing remote execution, as well as resource control in nodes.

To [configure](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#modules) a module of this type in the configuration file:

```json
{"type" : "RemoteExecutionModule", "name": "$NAME"}
```
where
- `$NAME`: Is a custom name for the module given by the user

> The name of the module given by the `name` parameter, will also determine the way to refer to inputs and outputs of this particular module (which have hardcoded names). So if an inputs is hardcoded as `.in`, in a module with name `example`, then to refer to that input: `example.in`

# Inputs and Outputs

It provides the following inputs :

- A `DebugInput`: This type of input is present in all modules, and serves for delivering debug messages from the internal functionalities of the platform. For more information see the [wiki page](Debug-Input).
- `NodeLimitInput`: In charge of giving information about set limits in node's resources (normally to be sent to the nodes via REST)

and the following outputs:
- `NodeLimitOutput`:  Allows to limit a node’s resources (CPU usage).
- `SSHOutput`: Used for interacting with remote terminals via [SSH](https://en.wikipedia.org/wiki/SSH_(Secure_Shell)). Interaction in this context includes command execution and file exchange.

Inputs and outputs modules are named in a hardcoded way. This is important to remember while configuring the platform to create the [connections](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#connections). In the case of this particular module, the IOs are named in the following way:

Type | Role | Hardcoded Name
---|---|---
`DebugInput`| Input | `.debug`
`NodeLimitInput`| Input | `.limit.in`
`NodeLimitOutput`| Output | `.limit.out`
`SSHOutput`| Output | `.ssh.out`



## **Inputs**

In this section the input types that are included within this module and their functionalities are explained.

### - `DebugInput` (hardcoded name: `.debug`)

As mentioned before, this type of input is common to all modules.
For information regarding the functionalities it provides and its predefined commands, see the [DebugInput](Debug-Input) page.

<!-- FOR EACH MODULE WILL READ DIFFERENT THINGS, STILL NOT DONE IN PLATFORM CODE -->

### - `NodeLimitInput` (hardcoded name: `.limit.in`)

This input is used for sending the created resource limits to an output. Normally, this output is one [`GETOutput`](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/REST-Module#--getoutput) of a REST Module. This in order to create the resource that is to be consumed by the [limit script](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Limit-Script) running in the node. 

To see in detail how to use it see this [tutorial](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Running-Node-Resource-Limit).

#### **Predefined Commands**

In order to automatically create the REST resource, this input gives a pre-defined command (Again, intended to be connected to a [GETOutput](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/REST-Module#--getoutput)): 

- `set_limits $LIMITS` where `$LIMITS` is a json body containing the information required by the limit script, in which the CPU limits are specified


## **Outputs**

In this section the output types that are included within this module and their functionalities are explained. Also, the commands use to drive them are shown and explained.

### - `NodeLimitOutput` (hardcoded name: `.limit.out`)

This type of output is used for creating the resource limits (CPU) that are eventually sent to the machine(s).

To see in detail how to use it see this [tutorial](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Running-Node-Resource-Limit).

It provides the following functionalities:
- Limiting node's CPU resources

#### **Driving Commands**

In order to drive an output of this type, the following commands need to be used:

- `limit cores $TAG $CPU_LIMIT [$PERIOD_US]`: Creates the limits of CPU usage of a node.
    - `$TAG`: is the ID of the node to limit (ideally any running instance of an application should have the edge node name as part of the command that was used to start it)

    - `$CPU_LIMIT`: Is the percentage of cores or CPUs that the node will be limited to. E.g/ 0.5

    - `$PERIOD_US`: Based on how the CPU bandwidth is [limited](https://www.kernel.org/doc/Documentation/scheduler/sched-bwc.txt), this parameter allows to set the period (in microseconds) in which the tasks of the node to be limited will be executed. The quota is then calculated automatically having the period and cpu%. **This is an optional parameter, if not set, it will be set to `100000` by default**

### - `SSHOutput` (hardcoded name: `.ssh.out`)

This type of output is used for interacting with remote UNIX terminals (BASH) via SSH.

It provides the following functionalities:
- Execute commands in a remote machine
- Send files to a remote machine via [SCP](https://en.wikipedia.org/wiki/Secure_copy_protocol)

#### **Driving Commands**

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


# Example of usage

To understand the use of this module, two step-by-step examples are given in the wiki:

- In the [Node Resource Limit example](Running-Node-Resource-Limit) page, it is shown how to limit a node's CPU usage using this module.
- In the [SSH Example](SSH-Example) page, the use of the `SSHOutput` is shown, showcasing how to remotely execute commands and send files to a node/client.


