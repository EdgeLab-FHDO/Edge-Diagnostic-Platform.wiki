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
## Edge Node
## Edge Client
## Inputs and Outputs
## Connections
## Event
## Scenario
## Runner

