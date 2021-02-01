# AdvantEDGE Module

This module allows integration with [AdvantEDGE](https://github.com/InterDigitalInc/AdvantEDGE/wiki) emulation platform providing control over network resources as well.

AdvantEDGE is a controller software that emulates an edge infrastructure and network environment and provides a platform to deploy and test Edge applications in the form of *AdvantEDGE Scenarios* while also allowing to simulate many constraints including network characteristics. For more information, refer to [AdvantEDGE Documentation](https://github.com/InterDigitalInc/AdvantEDGE/wiki/platform-concepts)

To [configure](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#modules) a module of this type in the configuration file:

```json
{"type": "AdvantEdgeModule", "name": "$NAME", "port": "$PORT", "address": "$ADDRESS"}
```
where
- `$NAME`: Is a custom name for the module given by the user
- `$PORT`: Is the port where AdvantEDGE API is exposed (See note below).
- `$ADDRESS`: IP address where the AdvantEDGE API is exposed (See note below).

>AdvantEDGE is a REST-ful service and thus, when deployed, exposes [REST APIs](https://github.com/InterDigitalInc/AdvantEDGE/wiki/API-Documentation) to allow external connection. The platform uses this API, which although by default  is exposed on port 80 & 443 of the node where AdvantEDGE is deployed, can be exposed in any port, therefore requiring a port definition in the configuration as well as the nodes address.

> The name of the module given by the `name` parameter, will also determine the way to refer to inputs and outputs of this particular module (which have hardcoded names). So if an inputs is hardcoded as `.in`, in a module with name `example`, then to refer to that input: `example.in`

# Inputs and Outputs

It provides the following inputs :

- A `DebugInput`: This type of input is present in all modules, and serves for delivering debug messages from the internal functionalities of the platform. For more information see the [wiki page](Debug-Input).

and the following outputs:
- `AdvantEdgeClient`: Allows interaction with the emulation platform AdvantEDGE via its REST API

Inputs and outputs modules are named in a hardcoded way. This is important to remember while configuring the platform to create the [connections](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#connections). In the case of this particular module, the IOs are named in the following way:

Type | Role | Hardcoded Name
---|---|---
`DebugInput`| Input | `.debug`
`AdvantEdgeClient`| Output | `.out`


## **Inputs**

In this section the input types that are included within this module and their functionalities are explained.

### - `DebugInput` (hardcoded name: `.debug`)

As mentioned before, this type of input is common to all modules.
For information regarding the functionalities it provides and its predefined commands, see the [DebugInput](Debug-Input) page.

<!-- FOR EACH MODULE WILL READ DIFFERENT THINGS, STILL NOT DONE IN PLATFORM CODE -->

## **Outputs**

In this section the output types that are included within this module and their functionalities are explained. Also, the commands use to drive them are shown and explained.

### - `AdvantEdgeClient` (hardcoded name: `.out`)

This type of output is used for sending different request to the deployed AdvantEDGE REST API in order to use its functionalities.

It provides the following functionalities:
- AdvantEDGE Scenario creation
- AdvantEDGE Scenario deployment
- AdvantEDGE Scenario termination
- AdvantEDGE Scenario network characteristics definition (latency, jitter, throughput and packet loss)

#### **Driving Commands**

In order to drive an output of this type, the following commands need to be used:

- `advantEdge create $SCENARIO_NAME $SCENARIO_PATH`: Reads an AdvantEDGE Scenario from a JSON or YAML file located in `$PATH`. It then assigns it a `$SCENARIO_NAME` and sends it as a POST request to AdvantEDGE's API where the scenario is added to the platform scenario store.

- `advantEdge deploy $SCENARIO_NAME`: Deploys an Scenario (that should be in the scenario store first). It does so by creating a sandbox in the AdvantEDGE environment and deploying the scenario inside. The sandbox's name is given by `sandbox-$SCENARIO_NAME`, so for a scenario called `dummy`, the sandbox name will be `sandbox-dummy`

- `advantEdge terminate $SANDBOX_NAME` Terminates the scenario currently deployed on the sandbox with name `$SANDBOX_NAME` in AdvantEDGE.

- `advantEdge networkUpdate $SANDBOX_NAME, $ELEMENT_NAME $ELEMENT_TYPE $THROUGHPUT_DL $THROUGHPUT_UL $LATENCY $LATENCY_VARIATION $PACKET_LOSS`: Perform an update of the network characteristics of a certain element in a deployment (sandbox)
    - `$SANDBOX_NAME`: Name of the sandbox where the scenario is deployed
    - `$ELEMENT_NAME`: name of the element in the simulated network to which the network characteristic update will be applied.
    - `$ELEMENT_TYPE`: Type of element. Can be one of the following: SCENARIO, OPERATOR, OPERATOR-CELLULAR, ZONE, POA, POA-CELLULAR, EDGE, FOG, UE, DC, UE-APP, EDGE-APP, CLOUD-APP
    - The rest of the parameters of the command are the network characteristics. They are clearly defined [here](https://github.com/InterDigitalInc/AdvantEDGE/wiki/platform-concepts#network-characteristics)


# Example of usage

To understand the use of this module a step-by-step example can be seen in the [Running AdvantEDGE Example](Running-with-AdvantEDGE) page. 