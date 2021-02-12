# Match-making Modules

Match-making and in a more general way (edge) resource allocation is one of the platform's main functionalities. Summarized, its the task of assigning the "best" node to a certain application based on different criteria (can include performance, resources available, latency, etc.).

In a very simplified manner, the platform acts as an orchestrator between apps and nodes. See the image below

![Match-making](https://user-images.githubusercontent.com/64461123/107508673-af4e8f00-6ba1-11eb-84eb-638dd8f59cdf.png)

To understand the theoretical background behind the Match-Making process, refer to the [[Basics]] section. 

The different types of Match-making algorithms, perform this allocation based on different criteria. For each "type" of match-making, the platform has a different module that can be defined and used.

Currently the supported match-making modules are:
- [Random Match-making](Random-Match-Making-Module)   
- [Naive Match-making](Naive-Match-Making-Module)   
- Score-Based Match-making


# Node and client specification

<!-- TO DO: Add how the body of a node and the body of a client should be (for all cases of match-making)>
