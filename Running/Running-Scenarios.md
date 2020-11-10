In order to run scenarios in the platform, first is important to understand correctly their [[definition|Scenario-Definition]]. In summary, scenarios are a way of giving commands to the platform (events) in a timely manner.

As it can be seen in the [example](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Definition#example) provided in the definition page, in order to run a scenario it must be defined. There are different ways of defining scenarios and therefore different workflows to run them. They are presented below:

# 1. Manual Scenario Definition

 The scenario is defined before running the app, in a JSON file according to the schema previously detailed [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Definition#platform-specific-definition)

 ## Running Steps

 1. Create the scenario JSON file, detailing input commands and timing for each one of them. See the [model](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Definition#platform-specific-definition)

 2. Define the configuration of the platform in the `/src/main/resources/Configuration.json` file. Its required to define:
    - Input of type `ConsoleInput` called `console_in` 
    - `Scenario` input with the scenario name equal to the name defined in step #1
    - `MasterUtility` output, to be able to exit the app
    - `ScenarioDispatcher` output to control the scenario execution
    - Connections between `console_in` and the outputs
    - Depending on the scenario, specific outputs may be added as well as connection between the `Scenario` input and these outputs.
3. Run the application
4. Type the input command that was defined to map to the `dispatcher fromFile $PATH` control command in the `ScenarioDispatcher`. Replace `$PATH` with the path to the file created in step #1
5. Type the input command that was defined to map to the `dispatcher dispatcher run [-d (-r|-a) $START_TIME]` control command in the `ScenarioDispatcher`.

## Example

Assume we have created the file `src/main/resources/scenarios/dummyScenario.json` in the source code folder which contains the following:
```json
{
  "name" : "dummyScenario" ,
  "eventList" : [
    {
      "command" : "send1",
      "executionTime" : 1000
    },
    {
      "command" : "send2",
      "executionTime" : 3000
    },
    {
      "command" : "send3",
      "executionTime" : 10000
    }
  ]
}
```
In this file, we are defining an scenario that has 3 events:
- Event 1: Sends the command `send1` after 1 second
- Event 2: Sends the command `send2` two seconds after (3 seconds in absolute time)
- Event 3: Sends the command `send3` 7 seconds after (10 seconds in absolute time).

The next step, would be to edit the configuration file. For this, lets assume we want each command to just print something on the standard output:

Command | Print in STDOUT
---|---
`send1` | "First_Event_Happened"
`send2` | "Second_Event_Happened"
`send3` | "Third_Event_Happened"

So the configuration file, would look like this:

```json
{
  "ioData": {
      "inputs": [
        {"type": "ConsoleInput","name": "console_in"},
        {"type": "Scenario", "name": "dummyScenario"}
      ],
      "outputs": [
        {"type": "ConsoleOutput","name": "console_out"},
        {"type": "MasterUtility","name": "util"},
        {"type": "ScenarioDispatcher","name": "scenario_dispatcher"}
      ]
    },
  "connections" : [
    {
      "in" : "console_in",
      "out" : "util",
      "commands" : {
        "exit" : "util exit"
      }
    },
    {
      "in" : "console_in",
      "out" : "scenario_dispatcher",
      "commands" : {
        "load_scenario $path" : "dispatcher fromFile $path",
        "run_scenario" : "dispatcher run",
        "pause_scenario" : "dispatcher pause",
        "resume_scenario" : "dispatcher resume"
      }
    },
    {
      "in" : "dummyScenario",
      "out" : "console_out",
      "commands" : {
        "send1" : "console First_Event_Happened" ,
        "send2" : "console Second_Event_Happened" ,
        "send3" : "console Third_Event_Happened"
      }
    }
  ]
}
```
Note that we are using the simple version of the dispatcher's `run` command. For different behavior check [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#commands-4). Also we are using a [ConsoleOutput](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#console-output) to print to the terminal

Once both files are ready, we proceed to run the platform and type in the commands we defined in the configuration file:

![scenario1](https://user-images.githubusercontent.com/64461123/98669136-3dbc3600-2351-11eb-937a-6fbf0a35037b.gif)

# 2. Manual Definition and Runtime Editing

Another option to define a scenario, is to start from a existing file and edit it in run-time using a [ScenarioEditor](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#scenario-editor) output. 

The differences to way #1 are:
- A `ScenarioEditor` output (and a connection with `console_in`) are now required in the configuration
- Before loading and running the scenario in the dispatcher, it can now be modified (events added or removed) and must then be saved to a file (created automatically with the same name as the scenario). This "modified" file would be the one to be loaded to the `dispatcher fromFile $PATH` control command in the `ScenarioDispatcher`.

## Example 

Assume our `src/main/resources/scenarios/dummyScenario.json` is the same as the last example but now we want to repeat two events (added while running), so our timeline will be:

Event | Time of execution (s)
---|---
Event 1 | 1
Event 2 | 3
Event 3 | 10
Event 2 | 15
Event 1 | 17

Adding the necessary output and its connection, our configuration file would now look like this:

```json
{
  "ioData": {
    "inputs": [
      {"type": "ConsoleInput","name": "console_in"},
      {"type": "Scenario", "name": "dummyScenario"}
    ],
    "outputs": [
      {"type": "ConsoleOutput","name": "console_out"},
      {"type": "MasterUtility","name": "util"},
      {"type": "ScenarioDispatcher","name": "scenario_dispatcher"},
      {"type": "ScenarioEditor","name": "scenario_editor"}
    ]
  },
  "connections" : [
    {
      "in" : "console_in",
      "out" : "util",
      "commands" : {
        "exit" : "util exit"
      }
    },
    {
      "in" : "console_in",
      "out" : "scenario_dispatcher",
      "commands" : {
        "load_scenario $path" : "dispatcher fromFile $path",
        "run_scenario" : "dispatcher run",
        "pause_scenario" : "dispatcher pause",
        "resume_scenario" : "dispatcher resume"
      }
    },
    {
      "in" : "console_in",
      "out" : "scenario_editor",
      "commands" : {
        "add_event $command $execution_time" : "editor addEvent $command $execution_time",
        "delete_event" : "editor deleteEvent",
        "save_scenario $path" : "editor toFile $path",
        "read_scenario $path" : "editor fromFile $path"
      }
    },
    {
      "in" : "dummyScenario",
      "out" : "console_out",
      "commands" : {
        "send1" : "console First_Event_Happened" ,
        "send2" : "console Second_Event_Happened" ,
        "send3" : "console Third_Event_Happened"
      }
    }
  ]
}
```
Now after running the application, editing and then running the scenario would look like this:

![scenario2](https://user-images.githubusercontent.com/64461123/98673667-f8e7cd80-2357-11eb-928c-ed1c9f473a19.gif)

# 3. Run Time Scenario Definition
The last option is to do everything in run-time (including the scenario creation) using an output of the [ScenarioEditor](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#scenario-editor) type.

The only difference to the option #2 is that now, the command `create` in the `ScenarioEditor` is also mapped in the configuration.

## Example

Assume we have no scenario JSON file but want to create a Scenario with the same events as the first example, this means:

Event | Time of execution (s) | Command | Print 
---|--- | --- | ---
Event 1 | 1 | send1 | "First_Event_Happened"
Event 2 | 3 | send2 | "Second_Event_Happened"
Event 3 | 10 | send3 | "Third_Event_Happened"

We will call this scenario: "example". The automatically generated JSON file will have this same name.

So before running, the configuration file needs to be modified (adding the extra command and accounting for the new name of the scenario):

```json
{
  "ioData": {
    "inputs": [
      {"type": "ConsoleInput","name": "console_in"},
      {"type": "Scenario", "name": "example"}
    ],
    "outputs": [
      {"type": "ConsoleOutput","name": "console_out"},
      {"type": "MasterUtility","name": "util"},
      {"type": "ScenarioDispatcher","name": "scenario_dispatcher"},
      {"type": "ScenarioEditor","name": "scenario_editor"}
    ]
  },
  "connections" : [
    {
      "in" : "console_in",
      "out" : "util",
      "commands" : {
        "exit" : "util exit"
      }
    },
    {
      "in" : "console_in",
      "out" : "scenario_dispatcher",
      "commands" : {
        "load_scenario $path" : "dispatcher fromFile $path",
        "run_scenario" : "dispatcher run",
        "pause_scenario" : "dispatcher pause",
        "resume_scenario" : "dispatcher resume"
      }
    },
    {
      "in" : "console_in",
      "out" : "scenario_editor",
      "commands" : {
        "create_scenario $scenario_name" : "editor create $scenario_name",
        "add_event $command $execution_time" : "editor addEvent $command $execution_time",
        "delete_event" : "editor deleteEvent",
        "save_scenario $path" : "editor toFile $path",
        "read_scenario $path" : "editor fromFile $path"
      }
    },
    {
      "in" : "example",
      "out" : "console_out",
      "commands" : {
        "send1" : "console First_Event_Happened" ,
        "send2" : "console Second_Event_Happened" ,
        "send3" : "console Third_Event_Happened"
      }
    }
  ]
}
```
Then everything can be done in runtime:

![scenario3](https://user-images.githubusercontent.com/64461123/98675020-f9816380-2359-11eb-844e-628a24dd9a2b.gif)

The automatically generated scenario JSON file `src/main/resources/scenarios/example.json` can now be seen:

```json
{
  "name" : "example",
  "eventList" : [ {
    "command" : "send1",
    "executionTime" : 1000
  }, {
    "command" : "send2",
    "executionTime" : 3000
  }, {
    "command" : "send3",
    "executionTime" : 10000
  } ]
}
```

The file can be used as starting point for running or editing afterwards.

> Note: Its also possible to just have a `ScenarioEditor` output without a `ScenarioDispatcher`. In this case, the platform can be used for just creating scenario JSON files which can then (in another run) be loaded by a dispatcher.