# Installation

There is no installation needed to run to the platform, because it is developed as a [Gradle](https://docs.gradle.org/6.6/userguide/userguide.html) project. 

This means the source code comes with a `gradlew` wrapper that runs gradle even if not installed in your system

The only thing needed to be able to run is to clone the complete repo in any folder you can then access through a command line terminal.

# Configuration

Before running, the platform needs to be configured, specifically two things need to be defined:
1.	Inputs and Outputs of the Infrastructure Manager
2.	Connections between them and the commands which each input sends to its connected outputs.

The platform works by having inputs and outputs of different defined types, that perform certain functionality (RestInput for example, allows the platform to receive REST requests) and connecting them together via commands. These commands are read like a "dictionary" in the sense that a defined command in the input, maps to another command being sent to the output.

Its also important to understand that the platform runs a different thread for each of the defined inputs and their connections.

In order to specify all of this, the `/src/main/resources/Configuration.json` file is used in the following way:

## Inputs

Inputs are command sources for the platform. Based on what is read on an input, the platform perform a specific action or activates a specific output. 

In the `ioData` section, under `inputs`, the different inputs are defined. The basic definition of an input looks like:
```json
{"type": "ConsoleInput","name": "console_in"}
```
- The `type` parameter is to be filled with one the [[available input types|Input-Types]].

- The `name` parameter just gives the defined input instance a unique name, which will help in the next configuration steps to be able to refer to a specific instance. 

- For certain input types, the definition of a `port` is also possible. This again can be seen in the [[Input-Types]] section, and is defined like this:
  ```json
  {"type": "RestInput","name": "rest_in", "port":4567}
  ```

> Is important to mention that there always needs to be an input defined with `name : "console_in`. This is required by the platform to create the main thread and start working. Therefore, and to assure that commands can always be send from console, we recommend always having the following input defined:
  ```json
  {"type": "ConsoleInput","name": "console_in"}
  ```

## Outputs

Outputs are the platform's command targets. Based on readings from the inputs, or specific actions inside the program, the platform triggers the outputs to perform certain functionality or produce some resource.

Also in the `ioData` section of the configuration file, under `outputs`, the output instances are defined. The format is the same as with the inputs:

```json
{"type": "ConsoleOutput","name": "console_out"}
```
- For the available output types, and their functionality, refer to the [[Output Types|Output-Types]] page.
- As well as for the inputs, certain output types can include a port definition, for example:

    ```json
    {"type": "AdvantEdgeClient","name": "advant_e","port" : 10500}
    ```
    
## Connections

Once the I/O definition is done, the other necessary configuration is the connection definition.

A connection, in this context, is an interaction between one of the inputs and one of the outputs, defined by which commands in the input trigger which commands in the output.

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

# Running the app
- [ ] Mention how to run and also build(?)
- [ ] How to run from command line, show gif
## Default Configuration
- [ ] Show and explain current config file
## Functionalities
- [ ] Links to separate pages, explain in detail how to run each
* [[Scenarios|Running-Scenarios]]
* [[Match-making|Running-Match-making]]
* [[Node resource control|Running-Node-Resource-Limit]]
* [[AdvantEDGE Integration|Running-with-AdvantEDGE]]

# Exiting
- [ ] How to finish the execution
