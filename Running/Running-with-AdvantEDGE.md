[AdvantEDGE](https://github.com/InterDigitalInc/AdvantEDGE/wiki) is a controller software that emulates an edge infrastructure and network environment and provides a platform to deploy and test Edge applications in the form of *AdvantEDGE Scenarios*. These are really `.yaml` fileS that describe components of a macro-network with edge infrastructure and applications, while also allowing to simulate many constraints including network characteristics. For more information, refer to [AdvantEDGE Documentation](https://github.com/InterDigitalInc/AdvantEDGE/wiki/platform-concepts)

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
    - The required inputs and outputs are:
        - Input of type `ConsoleInput` called `console_in`
        - `MasterUtility` output for being able to exit the execution.
        - `AdvantEdgeClient` output defined with the address and port in which the controller API is exposed.
    - The required connections are:
        - Between the `ConsoleInput` and `MasterUtility` to exit.
        - Between the `ConsoleInput` and `AdvantEdgeClient`to trigger all the control events

4. Create an AdvantEDGE scenario file
5. Run the platform
6. Create the scenario in the AdvantEDGE deployment
7. Deploy the scenario
8. [Optional] Modify any network characteristics of any component in the scenario's defined network
9. Terminate the scenario

# Example

```json
{
  "ioData": {
      "inputs": [
        {"type": "ConsoleInput","name": "console_in"}
      ],
      "outputs": [
        {"type": "MasterUtility","name": "util"},
        {"type": "AdvantEdgeClient","name": "advant_e","address" : "http://localhost", "port" : 10500}
      ]
    },
  "connections" : [
    {
      "in" : "console_in",
      "out" : "util",
      "commands" : {
        "exit" : "util exit"
      }
    },
    {
      "in" : "console_in",
      "out" : "advant_e",
      "commands" : {
        "ae_create_scenario $scenario_name $scenario_path" : "advantEdge create $scenario_name $scenario_path",
        "ae_deploy_scenario $scenario_name" : "advantEdge deploy $scenario_name",
        "ae_terminate_active $sandbox_name" : "advantEdge terminate $sandbox_name",
        "ae_update_nw_char $SANDBOX_NAME, $ELEMENT_NAME $ELEMENT_TYPE $THROUGHPUT_DL $THROUGHPUT_UL $LATENCY $LATENCY_VARIATION $PACKET_LOSS" : "advantEdge networkUpdate $SANDBOX_NAME, $ELEMENT_NAME $ELEMENT_TYPE $THROUGHPUT_DL $THROUGHPUT_UL $LATENCY $LATENCY_VARIATION $PACKET_LOSS"
      }
    }
  ]
}
```