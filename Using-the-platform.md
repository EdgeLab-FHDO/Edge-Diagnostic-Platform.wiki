# Installation

There is no installation needed to run to the platform, because it is developed as a [Gradle](https://docs.gradle.org/6.6/userguide/userguide.html) project. 

This means the source code comes with a `gradlew` wrapper that runs gradle even if not installed in your system

The only thing needed to be able to run is to clone the complete repo in any folder you can then access through a command line terminal.

# Configuration

Before running, the platform needs to be configured, specifically two things need to be defined:
1.	Inputs and Outputs of the Infrastructure Manager
2.	Connections between them and the commands which each input sends to its connected outputs.

The platform works by having inputs and outputs of diferent defined types, that perfom certain functionality (RestInput for example, allows the platform to receive REST requests) and connecting them together via commands. These commands are read like a "dictionary" in the sense that a defined command in the input, maps to another command being sent to the output.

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

- [ ] Explain each output
## Connections
- [ ] Explain connection definition and meaning

### Commands
- [ ] Explain the command meaning
- [ ] Parameter mapping
- [ ] Section with available commands(?)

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
