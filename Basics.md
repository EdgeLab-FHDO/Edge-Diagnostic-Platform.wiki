# General Terms and definitions
## Edge Computing

Edge computing is a computing paradigm that comes as the next step from cloud computing regarding remote data processing and storage.

It brings computation and data storage resources closer to the applications, improving latency and saving bandwidth, among many other advantages.

This is shown in the following diagram:

![edge](https://user-images.githubusercontent.com/64461123/99564388-ab5c0800-29ca-11eb-94f2-758fbe81d4b3.png)

It is clear that "the edge" can be defined in different locations according to existing infrastructure and the application context. As a general definition an Edge resource any computing and network resource in the path between data producers and the cloud.

For more information about Edge Computing check:
- [The wikipedia article](https://en.wikipedia.org/wiki/Edge_computing)
- [This definition and video by IBM](https://www.ibm.com/cloud/what-is-edge-computing)


### **Edge Node**

An edge node (or server) can be defined as any device present on the edge of the network that provides computing and/or data storage capabilities. 

Each server can have different resources available, located in different distances to the client and the cloud, different operating systems, and even different natures, as there can exist physical as well as virtualized edge nodes. 

Normally, the nodes are aware of their location (both geographical and in the network) as well as of their resources and available functionalities, this can eventually allow for an optimized allocation, which translates in lower latencies possible with high performances.

#### **Virtualized Infrastructure:** 

It possible for nodes to be virtual, in the sense that there is no physical edge nodes but they are virtualizations in real hardware (In the form of virtual machines or containers for example). This piece of HW can also be used for many other things unrelated to the edge infrastructure. This concept can be taken to the next level by platforms like [AdvantEDGE](https://github.com/InterDigitalInc/AdvantEDGE/wiki) which simulate an entire infrastructure (node interconnection) based on docker containers. 

### **Edge Client**

An edge client can be defined as any application, running in a data source (mobile phones, IoT devices, automobiles, VR headsets, web applications, etc.) which will connect to an edge deployed infrastructure to take advantage of one or many of the benefits it brings (Computational offloading, bandwidth, privacy, etc.).

These can be of different types: 

- **Edge Accelerated – Cloud Native**: Applications designed to run in the cloud, with acceptable performance but use edge resources when possible to increase quality of service.

- **Edge Enhanced - Device Native**: Applications that run on the devices and can deliver results locally but when a connection to an edge resource is available, they are able to offload functionalities to the edge nodes improving for example quality or resolution of the results.

- **Edge Native**: Applications developed specifically for their use with edge resources. They depend on an edge node to work correctly and allow to use the full potential of an edge infrastructure.

### Match Making

### Infrastructure Analysis

## Performance Measurement
### E2E Latency
### Jitter
### Throughput
### Packet loss

# Platform Terms and definitions

The following definitions show the way certain concepts are understood by the platform and how they should be used when using it.

## Edge Node

## Edge Client

## Inputs and Outputs

The inputs and outputs are the building blocks of the edge diagnostics platform.

**Inputs** are command sources for the platform. Based on what is read on an input, the platform will perform a specific action or activate a specific output. 

**Outputs** are the platform's command targets. Based on readings from the inputs, or specific actions inside the program, the platform triggers the outputs to perform certain functionality or produce some resource.

There is different types of [Inputs](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Input-Types) and [Outputs](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types) supported by the platform, according to the different functionalities.

## Connections

Connections, allow for configuration of the platform. It creates routes between input and output instances allowing them to work together

In other words, is an interaction between one of the inputs and one of the outputs, defined by which commands in the input trigger which commands in the output.


## Events and Scenarios

An Event, is understood as a command sent to the platform in order to perform a specific operation in a given time. This means, an event is described by the command it sends and the time instant in which this command should be executed.

Events can contain anything from triggering platform's functionalities, to loading files, sending REST resources or printing to console. 

A Scenario, on the other hand, is defined as a series of events that happen with a defined and guaranteed total timing. 

To understand events and scenarios in more detail, as well as how to define and use them, check the [Scenario Definition](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Definition) page.

## Runner

In the platform, for each declared input instance, a thread will be created. This allows the platform to read from each input, process the command and trigger the appropriate (connected) outputs. This thread related to an input is called a Runner.

A runner may have multiple outputs but only one input defined in the configuration.

> Note that a runner is generated for each instance, not input type, so if N instances of the same input type are declared, N runners will be created.

By default, the main thread, or main runner runs with console input as defined input.