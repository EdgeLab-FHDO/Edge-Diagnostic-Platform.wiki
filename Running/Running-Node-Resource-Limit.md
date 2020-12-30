Control of node resources is an important feature of the Edge Diagnostics Platform. 

Currently, the platform supports limiting the following resources in a node:
- CPU Usage

Instructions on how to run these limits as well as examples are shown below.

# CPU Usage Limitation

By making use of [[Software|Limit-Script]] running in the nodes, the platform can limit the percentage of CPU used by processes in a machine.

Given that in a real infrastructure, the complete machine will not only be running processes equivalent to the edge node, the limit is done by selecting the processes that are relative to the edge deployment and limiting them.

Check the [[Limit Script|Limit-Script]] section to see how the limits are read and executed in each machine.

## Running Steps

1. Configure the platform to perform Node Resource Control. For this, the configuration file needs to be defined in the following way (This can be the `src/main/resources/Configuration.json` file or any other):

    - The required inputs and outputs are: 
        - Input of type `ConsoleInput` called `console_in` 
        - `NodeResourceLimiter` input for creating the resource to be sent via REST.
        - `NodeResourceLimiter` output for creating the limit
        - `GenericGET` output for producing the REST resource needed for limiting the CPU.
        - `MasterUtility` output for being able to exit the execution.

    - The connections required are:
        - Between the `ConsoleInput` and `MasterUtility` to start the rest server and exit.
        - Between the `ConsoleInput` and `NodeResourceLimiter` to control which processes get limited.
        - Between the `NodeResourceLimiter` and `GenericGET` to create the REST resource to be consumed

2. Follow the [steps](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Limit-Script#Running-the-script) for running the `limit.sh` script in each of the nodes. Have in mind that the address where the limit resource will be made available is defined in the `GenericGET` output.

3. Run the platform
4. ~~Start the REST server~~ **See note**
5. Type in the input command defined to map to the `limit cores $TAG $CPU_LIMIT [$PERIOD_US]` control command in the [NodeResourceLimiter](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#node-limiter)
6. Connect the `NodeResourceLimiter` to the `GenericGET` output via its [predefined command](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Input-Types#pre-defined-commands-2) : `set_limits $LIMITS`
7. In all machines where the `limit.sh` script is running, the processes that are related to `$TAG` will be limited.

>  As of right now, the platform performs an "autostart" for all declared inputs, so step 4. can be safely skipped

## Example

Like explained above, the first step is to define the configuration file. Having in mind all necessary definition, a correctly defined file would look like:

```json
{
  "ioData": {
    "inputs": [
      {"type": "ConsoleInput","name": "console_in"},
      {"type":  "NodeResourceLimiter", "name": "limit"}
    ],
    "outputs": [
      {"type": "MasterUtility","name": "util"},
      {"type": "GenericGET","name": "rest_limit", "address": "/limit","port": 4567},
      {"type": "NodeResourceLimiter", "name": "limit"}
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
      "in" : "console_in",
      "out" : "limit",
      "commands" : {
        "limit_node $tag $CPU_limit" : "limit cores $tag $CPU_limit"
      }
    },
    {
      "in" : "limit",
      "out" : "rest_limit",
      "commands" : {
        "set_limits $limits" : "toGET resource $limits"
      }
    }
  ]
}
```
Note that:
- The REST server is defined on the port `4567`
- The simple version of the `limit cpu $TAG $CPU_LIMIT [$PERIOD_US]` command is used where the period is left by default in `100000`. Check [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#rest-output) for more information.

### **Virtual Machine**

We will use a linux virtual machine to simulate the nodes and the processes. In our case, we mounted an Ubuntu 19.10 image using [Virtual Box](https://www.virtualbox.org/).

> Make sure to copy the `src/main/bash/NodeLimit/limit.sh` file into the VM. Also, find the IP address of the machine you are running the platform in.

For simulating processes in this example, we will use a very simple bash script called `dummy.sh`:

```bash
#!/usr/bin/env/ bash
while :
do
    echo "Executing something in node with tag: $1"
    sleep 5
done
```
This script receives the node tag as a parameter and prints a message in screen in an infinite loop (to stop type `ctrl + c`).

So, to simulate different nodes, we will deploy `dummy.sh` multiple times with different node tags in the virtual machine:
Node Tag | `dummy.sh` instances
---|---
node1 | 3
node2 | 2
node3 | 1

To do this, open different terminals and in each one type
```bash
bash dummy.sh node1
```
The terminal should start filling with the following message:
```
Executing something in node with tag: node1
```
Repeat this process for the other two terminals (for `node1`) and for the ones that have `node2` and `node3` as parameters (Total of 6 times)

Then open a new terminal and run the `limit.sh`
```bash
sudo bash limit.sh -v -a 69.250.229.220:4567/node/limit
```
> In here `69.250.229.220` is just an example IP, you should replace it with the IP address of the machine you are going to run the platform in.The port on the other hand, is the one defined in the configuration file above

Once everything is up and running in the virtual machine, go back and run the platform using:

```bat
.\gradlew --console=plain run
```

Finally, send a limit command for processes under `node1` to half of the CPU using:
```
limit_node node1 0.5
```

Go back to the virtual machine, and the terminal where `limit.sh` was run, now should display the following:

```shell
Processing new data available
Read tag: node1
Read Quota: 50000
Read Period: 100000
sudo cgclassify -g cpu:/node1 5970 5973 5977
```

Meaning that all three processes (their process ID shown) which were "deployed" to `node1` are put into a CPU Bandwidth limited group with the parameters read (Period and Quota) which means only 50% of the CPU is made available to them.

> The PIDs shown in the result `sudo cgclassify -g cpu:/node1 5970 5973 5977` will be different for each machine


