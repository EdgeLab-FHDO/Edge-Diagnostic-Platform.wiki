Control of node resources is an important feature of the Edge Diagnostics Platform. 

Currently, the platform supports limiting the following resources in a node:
- CPU Usage

Instructions on how to run these limits as well as examples are shown below.

# CPU Usage Limitation

By making use of [[Software|Limit-Script]] running in the nodes, the platform can limit the percentage of CPU used by processes in a machine.

Given that in a real infrastructure, the complete machine will not only be running processes equivalent to the edge node, the limit is done by selecting the processes that are relative to the edge deployment and limiting them.

Check the [[Limit Script|Limit-Script]] section to see how the limits are read and executed in each machine.

## Running Steps

1. Configure the platform to perform Node Resource Control. For this, the configuration file needs to be defined in the following way:

    - The required inputs and outputs are: 
        - Input of type `ConsoleInput` called `console_in` 
        - `RestInput` input for defining the port for the REST server.
        - `RestOutput` output for producing the REST resource needed for limiting the CPU.
        - `MasterUtility` output for being able to exit the execution and starting the REST server.

    - The connections required are:
        - Between the `ConsoleInput` and `MasterUtility` to start the rest server and exit.
        - Between the `ConsoleInput` and `RestOutput` to control which processes get limited.

2. Follow the [steps](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Limit-Script#Running-the-script) for running the `limit.sh` script in each of the nodes

3. Run the platform
4. Start the REST server
5. Type in the input command defined to map to the `restOut limit $TAG $CPU_LIMIT [$PERIOD_US]` control command in the [RestOutput](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#rest-output)
6. In all machines where the `limit.sh` script is running, the processes that are related to `$TAG` will be limited.

## Example

Like explained above, the first step is to define the configuration file. Having in mind all necessary definition, a correctly defined file would look like:

```json
{
  "ioData": {
      "inputs": [
        {"type": "ConsoleInput","name": "console_in"},
        {"type": "RestInput","name": "rest_in", "port": 4567}
      ],
      "outputs": [
        {"type": "RestOutput","name": "rest_out"},
        {"type": "MasterUtility","name": "util"}
      ]
    },
  "connections" : [
    {
      "in" : "console_in",
      "out" : "util",
      "commands" : {
        "exit" : "util exit",
        "start_rest_server" : "util runRunner RestServer"
      }
    },
    {
      "in" : "console_in",
      "out" : "rest_out",
      "commands" : {
        "limit_node $tag $CPU_limit" : "restOut limit $tag $CPU_limit"
      }
    }
  ]
}
```
Note that:
- The REST server is defined on the port `4567`
- The simple version of the `restOut limit $TAG $CPU_LIMIT [$PERIOD_US]` command is used where the period is left by default in `100000`. Check [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#rest-output) for more information.

