# REST Module

This module allows the platform to have a global access point to communicate with external entities (apps, nodes). It provides the functionality of creating and defining a REST API, which is entirely customizable from configuration of the platform. 

To [configure](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#modules) a module of this type in the configuration file:

```json
{
    "type" : "RESTModule",
    "name":  "$NAME",
    "port": "$PORT",
    "baseURL": "$BASE_URL",
    "POST" : [
    {"name" : "$POST_INPUT_NAME","URL": "$POST_INPUT_URL","command": "$POST_INPUT_COMMAND","information":  ["$DATA_TO_EXTRACT"]},
    ],
    "GET" : [
    {"name" : "$GET_OUTPUT_NAME", "URL":  "$GET_OUTPUT_URL"}
    ]
}
```
where
- `$NAME`: Is a custom name for the module given by the user
- `$PORT`: Is the port where the REST API will be exposed for external agents
- `$BASE_URL`: Is the base url used to defined all REST routes. For example, if `$BASE_URL` was `"rest"`, then all request should be made to paths starting with `http://<IP_ADDRESS>:$PORT/rest/`.

As this module allows for complete flexibility while defining requests routes, in the `POST` section, different [POST Inputs](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/REST-Module#--postinput) can be defined (according to their own JSON definition) to create routes for incoming POST requests. Same things goes with the `GET` section, where routes to respond to incoming GET Requests, in the form of [GET Outputs](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/REST-Module#--getoutput) can be defined. See below for an detailed explanation of the corresponding JSON definitions.

> The name of the module given by the `name` parameter, will also determine the way to refer to inputs and outputs of this particular module. In case of this module, the names are **not hardcoded**. So, their name will depend on definition, but will still be referred to with the usual format of `MODULE_NAME.IO_NAME`.

Once configured, when starting the module (either automatically with [`autostart`](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app) or manually without it), the underlying REST server will be initialized and the defined routes will be created.


# Inputs and Outputs

It provides the following inputs :

- A `DebugInput`: This type of input is present in all modules, and serves for delivering debug messages from the internal functionalities of the platform. For more information see the [wiki page](Debug-Input).
- `POSTInput`: Inputs of this type, which deal with information in incoming POST requests, can be added to the module without limitation of number.

and the following outputs:
- `GETOutput`: Outputs of this type, which deal with responding incoming GET requests, can also be added to the module without worrying about quantity.

In this module, contrary to others, Inputs and outputs modules are **not** named in a hardcoded way, except for the `.debug` input present in all modules. This is important to remember while configuring the platform to create the [connections](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#connections). 

The only hardcoded name is as mentioned the one of the `DebugInput`:

Type | Role | Hardcoded Name
---|---|---
`DebugInput`| Input | `.debug`

POST and GET IOs are named according to their own defined name, prefixed by the module name


## **Inputs**

In this section the input types that are included within this module and their functionalities are explained.

### - `DebugInput` (hardcoded name: `.debug`)

As mentioned before, this type of input is common to all modules.
For information regarding the functionalities it provides and its predefined commands, see the [DebugInput](Debug-Input) page.

<!-- FOR EACH MODULE WILL READ DIFFERENT THINGS, STILL NOT DONE IN PLATFORM CODE -->

### - `POSTInput`

This input type refers to the incoming POST requests and adding one in the module, allows the platform to act based on the incoming request and perform different operations.

It works by processing the request body and has two different configurations depending on what will be sent to the platform when read. It can be configured to pass the entire JSON request body or to extract values of fields inside the body to pass them to the platform.

To define it:
```json
{"name" : "$NAME","URL": "$URL","command": "$COMMAND","information": [$DATA_TO_EXTRACT]}
```
The information shown in the definition is:
- `$NAME`: Name of the POST input. When defining connections, to refer to this input: `$REST_MODULE_NAME.$NAME`.
- `$URL`: URL where the POST Handler will listen for requests. It is added to the base URL declared in the module's definition
- `$COMMAND` and `$DATA_TO_EXTRACT`: `$COMMAND` refers to the command that this input will send to the platform when read. `$DATA_TO_EXTRACT` specifies which information (field values) to look for in the body to extract. Depending on the desired behavior, the definitions change. This is clearly explained in [this page](Configuring-REST-Input)


#### **Predefined Commands**

As this is a customizable input, the commands are defined together with the input itself, therefore it has no predefined commands

These commands are important to have in mind while defining connections with an input of this type.


## **Outputs**

In this section the output types that are included within this module and their functionalities are explained. Also, the commands use to drive them are shown and explained.

### - `GETOutput`

This type of output is used for creating REST resources as response to certain actions or requests. The resources are then to be consumed by an application or node via a GET request. 

Outputs of this type represent generic GET routes that can be customized regarding URL. This customization includes the creation of routes that handle named parameters in the path (for example parameter `name` in `/hello/:name`).

It provides the following functionalities:
- Creation of REST Resources to be consumed by GET requests (Both normal request and with path parameters)

To define it:
```json
{"name" : "$NAME", "URL":  "$URL"}
```
Where:
- `$NAME`: Name of the GET output. When defining connections, to refer to this output: `$REST_MODULE_NAME.$NAME`.
- `$URL`: URL where the GET Handler will listen for requests. It is added to the base URL declared in the module's definition

#### **Driving Commands**

In order to drive an output of this type, the following commands need to be used:

- `toGET resource [$PARAMETER] $BODY`: Creates a REST resource that can be consumed in the defined URL
  - `$BODY` is what the resource contains (Body of the get request). Is normally a JSON body
  - `$PARAMETER` this is only to be used, if the output is defined with a parameterized URL (e.g. `/hello/:name`). If that is the case, a value for the defined parameter should be passed together with the body. This is for example the case, when executing MatchMaking. For more information see [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Running-Match-making)



# Example of usage

To understand the use of this module, and the configuration and connection of its inputs and outputs a step-by-step example can be seen in the [REST Example](REST-Example) page. 

