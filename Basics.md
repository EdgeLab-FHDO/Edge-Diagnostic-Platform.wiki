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

When dealing with clients and node so different between each of them and having in mind that the different clients or applications don't consume the same amount of resources (CPU, Memory, etc.) and maybe do not need the same performance, match making is the action of selecting one (or many) appropriate nodes for an application.

In other words, match-making is quite literally matching a requesting client with the best (theoretically) node(s) to run it.

According to the [ETSI Mobile Edge Computing Standard](https://www.etsi.org/deliver/etsi_gs/MEC/001_099/003/02.01.01_60/gs_MEC003v020101p.pdf) this selection is to be made by an orchestrator which has an overview of the clients and nodes available and uses constraints like latency, available resources, available services, among others, to make its decision. 


## Performance Measurement

The quality of service (QoS) of a given service (network, cloud computing service, etc.) is defined as the measurement of performance which relates with the satisfaction of the user.

To be able to measure this performance, metrics are used according to the service in question.

For evaluating cloud and edge infrastructure performance, different measurements can be used categorized for example in communication, computing, memory, storage, scalability and variability evaluation measurements . 

This metrics, provide an insight into the infrastructure’s performance, allowing to compare it with similar deployments and diagnose possible errors and optimizations.

Below, are some of the most important metrics explained

### E2E Latency

End-to-end (E2E) latency is defined as the total time it takes for an application to produce a result for a given input. 

Being E2E means accounting for not only computing times but also communication or virtualization delays and in general any delay that appears on the path of the data. 

An example, showing an edge video processing scenario is shown to illustrate the concept of E2E Latency.

![image](https://user-images.githubusercontent.com/64461123/99960681-70bceb80-2d8d-11eb-80f6-5d9d700d1961.png)

### Jitter

Jitter is the variance in network latency, in other words how stable is the value measured for the latency. 

Jitter is a random phenomenon, nevertheless, is mostly undesired specially for applications that not only require low latency, but also a stable value. 
This is measured, by looking at the distribution of the latency in the packets sent in a given moment or scenario.

![image](https://user-images.githubusercontent.com/64461123/99975408-7a9d1980-2da2-11eb-98a3-0a44137b6cfe.png)


### Throughput

A system’s throughput can be defined as the successful number of messages received in a timeframe.

In practice, and when evaluating performance of real infrastructure, this concept is no different from a bandwidth measurement (the actual throughput is equal to the effective bandwidth)

This means, that the throughput of a system effectively shows the maximum amount of data the system can handle (measured in bits per second) and is influenced by the system’s theoretical bandwidth and latency constraints, as well as other factors like signal-to-noise ratio and hardware limitations (thus in both directions might be different).

For more information and examples check:
- [This article in DNSStuff](https://www.dnsstuff.com/network-throughput-bandwidth)
- [This article and example](https://www.sas.co.uk/blog/what-is-network-latency-how-do-you-use-a-latency-calculator-to-calculate-throughput)

### Packet loss

This metric relates to the amount of loss packages (in relation with the number of sent ones) in a given communication scenario.

Specifically, packet loss occurs when one or more packets of data across a network fail to reach their destination. This can be caused mainly by network congestion or random bit errors due to different external conditions (like weather or electromagnetic field, etc.) in the case of wireless communication.

### CPU Usage

This metric shows how much computational work a given processing system performs. Is normally measured in percentage of CPU Load.

Is important to measure it (along with other resource utilization metrics) in order to identify bottlenecks in the network, and even more to check an even distribution of load in a distributed heterogenous environment like an edge infrastructure. 


# Platform Terms and definitions

The following definitions show the way certain concepts are understood by the platform and how they should be used when using it.

## Edge Node
The platform works with an abstraction of an Edge node.
This abstraction, or model, defines the edge node as an object with the following characteristics:

Characteristic  | Description | Example
---|---|---
ID  | Unique identifier of the node, it will be used to reference this node | `"node_1"`
Access address  | IP address (and port) of the node, where clients can access their services | `"172.10.0.111:10800"`
Status  | Whether the node is still connected to a certain client  or not | `true`

## Edge Client

Same as with edge nodes, the platform also works with an abstraction of the edge clients. Its is defined by the following characteristics:

Characteristic | Description | Example
---|---|---
ID  | Unique identifier of the client | `"client_1"`

## Modules

Modules are the building blocks of the edge diagnostics platform. A module is defined as a collection of predefined inputs and outputs which also has data about their connection either between each other or with other modules.

As the system aims to be highly configurable, modules can be added before deploying by the user in the configuration file and the connections between inputs and outputs of the different defined modules can be created there as well.

There is different defined types of [Modules](Modules/Modules.md) supported by the platform, according to the different functionalities.

## Inputs and Outputs

The inputs and outputs are the building blocks of modules.

**Inputs** are command sources for the platform. Based on what is read on an input, the platform will perform a specific action or activate a specific output. 

**Outputs** are the platform's command targets. Based on readings from the inputs, or specific actions inside the program, the platform triggers the outputs to perform certain functionality or produce some resource.

There is different types of inputs and outputs supported by the platform, according to the different functionalities. They can be seen in the corresponding wiki page for each module. However, using them is done by using [modules](Modules/Modules.md) which encapsulate the necessary inputs and outputs for certain functionality

## Connections

Connections, allow for configuration of the platform. It creates routes between modules (input and output instances) allowing them to work together

In other words, is an interaction between one of the inputs of a module and one of the outputs of another (or even the same) module, defined by which commands in the input trigger which commands in the output.


## Events and Scenarios

An Event, is understood as a command sent to the platform in order to perform a specific operation in a given time. This means, an event is described by the command it sends and the time instant in which this command should be executed.

Events can contain anything from triggering platform's functionalities, to loading files, sending REST resources or printing to console. 

A Scenario, on the other hand, is defined as a series of events that happen with a defined and guaranteed total timing. 

To understand events and scenarios in more detail, as well as how to define and use them, check the [Scenario Definition](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Definition) page.

## Runner

In the platform, for each declared input instance, a thread will be created. This allows the platform to read from each input, process the command and trigger the appropriate (connected) outputs. This thread related to an input is called a Runner.

> Note that a runner is generated for each instance, not input type, so if N instances of the same input type are declared, N runners will be created.
