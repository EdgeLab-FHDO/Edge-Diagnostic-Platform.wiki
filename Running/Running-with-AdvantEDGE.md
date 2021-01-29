[AdvantEDGE](https://github.com/InterDigitalInc/AdvantEDGE/wiki) is a controller software that emulates an edge infrastructure and network environment and provides a platform to deploy and test Edge applications in the form of *AdvantEDGE Scenarios*. These are really `.yaml` files that describe components of a macro-network with edge infrastructure and applications, while also allowing to simulate many constraints including network characteristics. For more information, refer to [AdvantEDGE Documentation](https://github.com/InterDigitalInc/AdvantEDGE/wiki/platform-concepts)

The edge diagnostics platform has the functionality to interface with an AdvantEDGE deployment (via its [REST API](https://github.com/InterDigitalInc/AdvantEDGE/wiki/API-Documentation)) , and in this way, interact with a simulated edge infrastructure. It does so by having the following features:

- AdvantEDGE Scenario creation
- AdvantEDGE Scenario deployment
- AdvantEDGE Scenario termination
- AdvantEDGE Scenario [network characteristics](https://github.com/InterDigitalInc/AdvantEDGE/wiki/platform-concepts#network-characteristics) definition for any component of the network (latency, jitter, throughput and packet loss).

How to run the different functionalities as well as examples are shown below

# Running Steps

1. In order to interact with an AdvantEDGE deployment, it clear access to one is needed. To deploy AdvantEDGE in your machine (or any other) follow the instructions [here](https://github.com/InterDigitalInc/AdvantEDGE/wiki/deploy-advantedge).

2. Once the AdvantEDGE deployment is configured and up and running, make note of the IP address of the machine in which is deployed, and also the port in which the [controller REST API](https://github.com/InterDigitalInc/AdvantEDGE/wiki/API-Documentation) is exposed. 
    > By default the controller API is exposed on port 80 & 443 of the node where AdvantEDGE is deployed.

3. Modify the configuration file (`/src/main/resources/Configuration.json`) of the platform to allow for an AdvantEDGE interaction. This means:
    - The required modules are:
        - `ConsoleModule` to interact with the platform
        - `UtilityModule` for being able to exit the execution.
        - `AdvantEdgeModule` defined with the address and port in which the controller API is exposed.
    - The required connections are:
        - Between the `ConsoleModule` input and the `.control` output in the `UtilityModule` to exit.
        - Between the `ConsoleModule` input and the `.out` output in the `AdvantEdgeModule`to trigger all the control events

4. Create an AdvantEDGE scenario file
5. Run the platform
6. Create the scenario in the AdvantEDGE deployment
7. Deploy the scenario
8. [Optional] Modify any network characteristics of any component in the scenario's defined network
9. Terminate the scenario

# Example

First, make sure to have a working deployment of advantEDGE. All steps to deploy it, are specified [here](https://github.com/InterDigitalInc/AdvantEDGE/wiki/deploy-advantedge).

Once that is ready, make note of the IP address and port in which advantEDGE is exposed. For this example, lets assume you have the following:

IP | Port
---|---
192.168.0.203 | 80

Use a browser (AdvantEDGE recommends Google Chrome) to access the IP and see the AdvantEDGE GUI

For this example we are using the "My first scenario" example provided in [AdvantEDGE documentation](https://github.com/InterDigitalInc/AdvantEDGE/wiki/first-scenario). After following the instructions there (only creating the scenario not deploying), export the scenario, by clicking on the "Export" button in the top part. This creates a YAML file describing the scenario, and is all that is needed for the ED Platform to run. For this example, we will work with the following information:

Scenario Name | File Name | File Path
---|---|---
my-first-scenario | `my-first-scenario.yaml` | `src/main/resources/AdvantEdge/my-first-scenario.yaml`

After having the file, delete the scenario from AdvantEDGE in order to be able to create it again using the platform.

Next, and following the steps above, the configuration of the platform (Edge Diagnostics Platform) should be modified. Following all instructions, the configuration file could look like this:

```json
{
  "modules": [
    {"type": "ConsoleModule", "name": "console"},
    {"type": "UtilityModule", "name": "util"},
    {"type": "AdvantEdgeModule", "name": "ae", "port": 80, "address": "http://192.168.0.203"}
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
      "in" : "console.in",
      "out" : "ae.out",
      "commands" : {
        "ae_create_scenario $scenario_name $scenario_path" : "advantEdge create $scenario_name $scenario_path",
        "ae_deploy_scenario $scenario_name" : "advantEdge deploy $scenario_name",
        "ae_terminate_active $sandbox_name" : "advantEdge terminate $sandbox_name",
        "ae_update_nw_char $SANDBOX_NAME $ELEMENT_NAME $ELEMENT_TYPE $THROUGHPUT_DL $THROUGHPUT_UL $LATENCY $LATENCY_VARIATION $PACKET_LOSS" : "advantEdge networkUpdate $SANDBOX_NAME $ELEMENT_NAME $ELEMENT_TYPE $THROUGHPUT_DL $THROUGHPUT_UL $LATENCY $LATENCY_VARIATION $PACKET_LOSS"
      }
    }
  ]
}
```
Note that:
- The IP and port are defined in the module definition
- Commands to control the [`.out`](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/AdvantEDGE-Module#--advantedgeclient-hardcoded-name-out) output in the AdvantEDGE Module, will be send from the terminal.

Once that is finished, the platform can be run by using:
```bat
.\gradlew --console=plain run
```
To create the scenario, based on the YAML file, type:
```
ae_create_scenario my-first-scenario src/main/resources/AdvantEdge/my-first-scenario.yaml
```

If you go back to the AdvantEDGE GUI, you can see that if you click on "Open", the scenario is now available

Before running the command:

![before](https://user-images.githubusercontent.com/64461123/99388376-cb5dcf80-28d5-11eb-873c-3221aee1de3f.png)

After:

![after](https://user-images.githubusercontent.com/64461123/99388548-0f50d480-28d6-11eb-98c6-661865582c98.png)

Once created in AdvantEDGE you can deploy the scenario by typing:
```
ae_deploy_scenario my-first-scenario
```
This command will create a sandbox with the name `sandbox-my-first-scenario` and deploy the scenario.

Once deployed, and in order to showcase all platform functionalities, we can send a Network Characteristics Update to any of the components. Lets assume, we want to change the NW characteristics of the `FOG` element called "fog1":
NW Characteristic | Actual Value | Desired Value
---|---|---
THROUGHPUT_DL | 1000 Mbps | 900 Mbps
THROUGHPUT_UL | 1000 Mbps | 700 Mbps
LATENCY | 0 ms | 10 ms
JITTER | 0 ms | 2 ms
PACKET_LOSS | 0% | 5%

In order to do that, type the following in the ED Platform command input:
```
ae_update_nw_char sandbox-my-first-scenario fog1 FOG 900 700 10 2 5
```

Finally, in order to terminate the scenario, type:
```
ae_terminate_active sandbox-my-first-scenario
```

And to exit the platform:
```
exit
```