# Scenario Module

This module gives the platform the functionality of definition, editing and deployment of [Scenarios](Scenario-Definition), defined as a series of events that happen with a defined and guaranteed timing. 

Each Scenario Module corresponds to one Scenario, and provides the necessary inputs and outputs to load, edit, run and save it. 

To [configure](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#modules) a module of this type in the configuration file:

```json
{"type": "ScenarioModule", "name": "$NAME", "path": "$PATH"}
```
where
- `$NAME`: Is a custom name for the module given by the user
- `$PATH`: Is the path of the JSON file where the scenario is defined. (See [this page](Scenario-Definition) for more information)

> The name of the module given by the `name` parameter, will also determine the way to refer to inputs and outputs of this particular module (which have hardcoded names). So if an inputs is hardcoded as `.in`, in a module with name `example`, then to refer to that input: `example.in`

# Inputs and Outputs

It provides the following inputs :

<!-- - A `DebugInput`: This type of input is present in all modules, and serves for delivering debug messages from the internal functionalities of the platform. For more information see the [wiki page](Debug-Input). -->
- `Scenario`: Represents the different events in the scenario as inputs of the system.

and the following outputs:
- `ScenarioDispatcher`
- `ScenarioEditor`

Inputs and outputs modules are named in a hardcoded way. This is important to remember while configuring the platform to create the [connections](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#connections). In the case of this particular module, the IOs are named in the following way:

Type | Role | Hardcoded Name
---|---|---
`Scenario`| Input | `.scenario`
`ScenarioDispatcher`| Output | `.dispatcher`
`ScenarioEditor`| Output | `.editor`

<!-- `DebugInput`| Input | `.debug` -->

## **Inputs**

In this section the input types that are included within this module and their functionalities are explained.

<!-- ### - `DebugInput` (hardcoded name: `.debug`)

FOR EACH MODULE WILL READ DIFFERENT THINGS, STILL NOT DONE IN PLATFORM CODE -->

### - `Scenario` (hardcoded name: `.scenario`)

An input of this type, allows to use a [Scenario](Scenario-Definition) as an input for the system. This is useful for declaring the different connections for the different events of the scenario in a clear way. 

#### **Predefined Commands**

The commands that will be read from this type of input are predefined in a way. They are the same commands that were previously defined, while creating the [scenario JSON file](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Definition#platform-specific-definition).

These commands are important to have in mind while defining connections with an input of this type.


## **Outputs**

In this section the output types that are included within this module and their functionalities are explained. Also, the commands use to drive them are shown and explained.

### - `ScenarioDispatcher` (hardcoded name: `.dispatcher`)

This type of output is used for executing (including running, pausing and stopping) [Scenarios](Scenario-Definition) by controlling the execution of its own module.

It provides the following functionalities:
- Running a Scenario
- Pausing a running Scenario
- Resuming a paused Scenario
- Stopping an Scenario's execution

#### **Driving Commands**

In order to drive an output of this type, the following commands need to be used:

- `dispatcher run [-d (-r|-a) $START_TIME]`: Runs the loaded Scenario. 
    - If the command is only `dispatcher run` the scenario is run right away.
    - If the `-d` flag is used, a delayed `$START_TIME` can be given using either the `-r` flag for a relative time or `-a` flag for an absolute time input (Milliseconds since UNIX epoch).

- `dispatcher pause`: Pauses the running Scenario. The paused scenario can only continue when the resume command is passed.

- `dispatcher resume`: Resumes a paused Scenario. If called on a non paused Scenario, it will have no effect.

- `dispatcher stop`: Stops a running scenario, in the sense that all events that haven't being executed yet, will not be executed ever. Cannot stop paused Scenarios

### - `ScenarioEditor` (hardcoded name: `.editor`)

This type of output is used for modifying the [Scenario](Scenario-Definition) inside its `ScenarioModule`.

It provides the following functionalities:
- Add and delete Events from a Scenario
- Saving a Scenario to a JSON file

#### **Driving Commands**

In order to drive an output of this type, the following commands need to be used:

- `editor addEvent $EVENT_NAME $EXECUTION_TIME`: Adds an event to the scenario of the module. The event description (See [here](Scenario-Definition)) requires: 
    - `$EVENT_NAME`: Command that the event will execute
    - `$EXECUTION_TIME`: Time point in which the event will be executed.
- `editor deleteEvent`: Deletes the last event added to an existing Scenario.
- `editor toFile $PATH`: Saves the scenario to a JSON file in `$PATH`. The name of the file will be the `ScenarioModule` name, so the `$PATH` should be to a folder. The file will have the format defined in the [Scenario Definition](Scenario-Definition). If this is not called after editing a Scenario, the changes will be lost when the platform stops running


# Example of usage

To understand the use of this module a step-by-step example can be seen in the [Running Scenarios Example](Running-Scenarios) page. 


