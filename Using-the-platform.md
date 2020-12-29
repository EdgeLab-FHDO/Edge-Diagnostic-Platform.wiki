# Installation

There is no installation needed to run to the platform, because it is developed as a [Gradle](https://docs.gradle.org/6.6/userguide/userguide.html) project. 

This means the source code comes with a `gradlew` wrapper that runs gradle even if not installed in your system

The only thing needed to be able to run is to clone the complete repo in any folder you can then access through a command line terminal.

# Configuration

Before running, the platform needs to be configured, specifically two things need to be defined:
1.	Inputs and Outputs of the Infrastructure Manager
2.	Connections between them and the commands which each input sends to its connected outputs.

The platform works by having [inputs and outputs](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Basics#inputs-and-outputs) of different defined types, that perform certain functionality (GenericPOST for example, allows the platform to receive POST REST requests) and connecting them together via commands. These commands are read like a "dictionary" in the sense that a defined command in the input, maps to another command being sent to the output.

Its also important to understand that the platform runs a different thread for each of the defined inputs and their connections.

By default the platform reads the `/src/main/resources/Configuration.json` file where all of this is specified. Therefore, to create custom configurations for specific use cases there are two options:

1. Modify the `/src/main/resources/Configuration.json` file
2. Create a new configuration `.json` file somewhere and pass the path as an argument when running the platform (See [below](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app))

Whatever option you choose, the configuration file has to contain the following information:

## Inputs

In the `ioData` section, under `inputs`, the different inputs are defined. The basic definition of an input looks like:
```json
{"type": "ConsoleInput","name": "console_in"}
```
- The `type` parameter is to be filled with one the [[available input types|Input-Types]].

- The `name` parameter just gives the defined input instance a unique name, which will help in the next configuration steps to be able to refer to a specific instance. 

- For certain input types, the definition of a `port` or an `address` among other parameters is also possible. This again can be seen in the [[Input-Types]] section, and it looks something like this:
  ```json
  {
    "type": "GenericPOST","name": "node_in_rest","address": "/node/register","port": 4567,
    "command" :  "register_node $body",
    "information": [],
    "@IOType" : "CustomCommand"
  }
  ```

> Is important to mention that there always needs to be an input defined with `name : "console_in`. This is required by the platform to create the main thread and start working. Therefore, and to assure that commands can always be send from console, we recommend always having the following input defined:
  ```json
  {"type": "ConsoleInput","name": "console_in"}
  ```

## Outputs

Also in the `ioData` section of the configuration file, under `outputs`, the output instances are defined. The format is the same as with the inputs:

```json
{"type": "ConsoleOutput","name": "console_out"}
```
- For the available output types, and their functionality, refer to the [[Output Types|Output-Types]] page.
- As well as for the inputs, certain output types can include a port definition (among other parameters), for example:

    ```json
    {"type": "AdvantEdgeClient","name": "advant_e","port" : 10500}
    ```
    
## Connections

Once the I/O definition is done, the other necessary configuration is the connection definition.

The model for defining a connection in the configuration file is: 

```json
{
      "in" : "$INPUT_NAME",
      "out" : "$OUTPUT_NAME",
      "commands" : {
        "$COMMAND_1" : "$RESPONSE_1" ,
        "$COMMAND_2" : "$RESPONSE_2" ,
        ...
      }
    }
```
- The `"in"` field contains the name of the input (defined in the input definition)
- The `"out"` field contains the name of the output (defined in the output definition)
- The `commands` field contains the commands that will be exchanged between input and output.

This way of defining connections allow for modularity and independence, allowing for example to have multiple outputs of the same type for a given input, or two inputs that send the same command to different outputs.

### Commands

Like mentioned before, a command element, is defined by pair of [command, response]. This means, which command in the input maps to which driving command (response) in the output.

For example, a command definition like the following:
```json
"exit" : "util exit"
```
means that whenever the defined input produces a reading equal to "`exit`", the command "`util exit`" will be sent to the defined output (In this particular case, it will be used to drive an output of the [MasterUtility type](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#master-utility)).

In order to know which commands to map, for which outputs, refer to the *Commands* section under each of the [output types](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types). Also, have in mind that some [input types](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Input-Types) have pre-defined commands that they produce automatically and also would need to be mapped when using them.

#### **Parameter mapping**

For output commands requiring parameters, these can also be defined in the command definition. 

For example, a [MasterUtility](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#commands) output, requires the parameter `$RUNNER_NAME` for its `runRunner` command. In the command definition, parameters can be set to be copied from the input command, by using the "$" symbol : 

```json
"start_runner $runner_name" : "util runRunner $runner_name"
```
In this case, whatever comes after "start_runner" (and the next whitespace) will be copied as the `$runner_name`.

Its also possible to pass "hard-coded" parameters to the outputs in the command definition:

```json
"start_rest_server" : "util runRunner RestServer"
```
In this case, no parameter is expected in the input because the parameter `RestServer` is already hardcoded.

Finally, is important to know that a separation by a space is enforced while reading the command. This is important to know how to define parameters that should be copied and also for the name of the input commands.S Based on this, the following examples will not be valid commands:
- `start runner $runner_name`
- `start_runner($runner_name)`
- `start_runner $runner name`
- Among others

## Example Configuration
It should be clear that the configuration file varies depending on the use case of the platform. However, in order to provide a clear view of all previously explained concepts and constraints, here is an example of a very basic configuration file:
 ```json
 {
  "ioData": {
      "inputs": [
        {"type": "ConsoleInput","name": "console_in"}
      ],
      "outputs": [
        {"type": "ConsoleOutput","name": "console_out"},
        {"type": "MasterUtility","name": "util"}
      ]
    },
  "connections" : [
    {
      "in" : "console_in",
      "out" : "console_out",
      "commands" : {
        "command1" : "console response1" ,
        "command2" : "console response2",
        "command3" : "console response3" ,
        "command4" : "console response4"
      }
    },
    {
      "in" : "console_in",
      "out" : "util",
      "commands" : {
        "exitPlatform" : "util exit"
      }
    }
  ]
}
 ```
With these example configuration, the platform will accept the defined commands in the console input and print the defined response in the standard output. When the command `exitPlatform` is typed in, the application would end.

# Running the app

As mentioned before, the platform is developed as a [Gradle](https://docs.gradle.org/6.6/userguide/userguide.html) project, therefore making it very simple to run, and not depending on any third party installs.

Once the configuration file is defined as explained in the last section, to run the platform follow these steps:

1. Open a Terminal (For example CMD or Powershell in Windows or Terminal in Linux).
2. Navigate to the folder where the source code is located (where the `build.gradle` file is located).
3. Run the following command:

    ```shell
    ./gradlew --console=plain run
    ```

    If you are on Windows:

    ```bat
    .\gradlew --console=plain run
    ``` 

    If you want to use a custom configuration file located in `<PATH>`:
    ```bat
    .\gradlew --console=plain run --args=<PATH>
    ```
The application should run, and start asking for an input command. This can be a command defined in the configuration file, under any of the connections for the [ConsoleInput](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Input-Types#console-input) with name `console_in`.

## Building from source

If you wanna build the application (Create `.jar` file), gradle also provides an easy way to do it: In the last step instead of `run`, type the following:

 ```shell
  ./gradlew build
  ```

  If you are on Windows:

  ```bat
  .\gradlew build
  ``` 

## Functionalities and Examples

In the following sections step-by-step instructions on running specific use-cases in the platform are presented, including commands, configuration files definition and examples:

- [[Scenarios|Running-Scenarios]]
- [[Match-making|Running-Match-making]]
- [[Node resource control|Running-Node-Resource-Limit]]
- [[AdvantEDGE Integration|Running-with-AdvantEDGE]]

# Exiting
To finish execution, the command defined to go to the master utility in the configuration file is typed into the console. 

For example, if in the configuration file:
```json
{
      "in" : "console_in",
      "out" : "util",
      "commands" : {
        "exit" : "util exit"
      }
    }
```
Typing `exit`, finishes the app's execution:

![C4vEZYhfEY](https://user-images.githubusercontent.com/64461123/98581134-511fc080-22c1-11eb-9f6a-9bb2cc400add.gif)
