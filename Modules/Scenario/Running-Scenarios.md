In order to run scenarios in the platform, first is important to understand correctly their [[definition|Scenario-Definition]]. In summary, scenarios are a way of giving commands to the platform (events) in a timely manner.

As it can be seen in the [example](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Definition#example) provided in the definition page, in order to run a scenario it must be defined. There are different ways of defining scenarios and therefore different workflows to run them. They are presented below:

# 1. Manual Scenario Definition

 The scenario is defined before running the app, in a JSON file according to the schema previously detailed [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Definition#platform-specific-definition)

 ## Running Steps

 1. Create the scenario JSON file, detailing input commands and timing for each one of them. See the [model](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Definition#platform-specific-definition)

 2. Define the configuration of the platform in the `/src/main/resources/Configuration.json` file (or in a custom file, while using the appropriate [command](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app)). Its required to define:
    - A `Console Module` to interact with the platform, and print the scenario commands
    - A `Scenario Module` created with a custom name and the path for the scenario JSON file
    - A `Utility Module` to be able to exit the app.
    - Connections between `console.in` and the `.dispatcher` output (to run the scenario) and the `.control` output (to exit the platform)
    - Depending on the scenario, specific connections between the `.scenario` input and the needed outputs.
3. Run the application
4. Type the input command that was defined to map to the `dispatcher dispatcher run [-d (-r|-a) $START_TIME]` control command in the `.dispatcher` output of the Scenario Module.

## Example

Assume we have created the file `src/test/resources/Modules/Scenario/exampleScenario.json` in the source code folder which contains the following:
```json
{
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



So in `src/test/resources/Modules/Scenario/ScenarioConfiguration.json` we will create a configuration file, which would look like this:

```json
{
  "modules": [
    {"type": "ConsoleModule", "name": "console"},
    {"type": "UtilityModule", "name": "util"},
    {"type": "ScenarioModule", "name": "example", "path": "src/test/resources/Modules/Scenario/exampleScenario.json"}
  ],

  "connections" : [
    {
      "in" : "example.scenario",
      "out" : "console.out",
      "commands" : {
        "send1" : "console First_Event_Happened" ,
        "send2" : "console Second_Event_Happened" ,
        "send3" : "console Third_Event_Happened"
      }
    },
    {
      "in" : "console.in",
      "out": "example.dispatcher",
      "commands": {
        "run_scenario" : "dispatcher run",
        "pause_scenario" : "dispatcher pause",
        "resume_scenario" : "dispatcher resume"
      }
    },
    {
      "in" : "console.in",
      "out" : "util.control",
      "commands" : {
        "exit" : "util exit"
      }
    }
  ]
}
```
> Note that we are using the simple version of the dispatcher's `run` command. For different behavior check [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Module#--scenariodispatcher-hardcoded-name-dispatcher). Also we are using the `.out` output of the `Console Module` to print to the terminal.

Once both files are ready, we proceed to run the platform, using the custom path configuration, for our defined configuration file:
```
.\gradlew --console=plain run --args="-c src/test/resources/Modules/Scenario/ScenarioConfiguration.json"
```
Then, we type in the commands we defined:

![HgP8iJLtaK](https://user-images.githubusercontent.com/64461123/106446365-749d7600-6480-11eb-9f80-917e9175dc26.gif)

# 2. Manual Definition and Runtime Editing

Other way to define an scenario, is to start from an existing scenario file and editing it in run-time (adding or removing events). This is possible when using the [`.editor`](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Module#--scenarioeditor-hardcoded-name-editor) output of the `ScenarioModule`.

Therefore, different to #1, the configuration file for this use case will need to define connections to the `.editor` output.

## Running Steps

The running steps are similar to use case #1, with the main difference being that when defining the configuration of the platform in the `/src/main/resources/Configuration.json` file (or in a custom file, while using the appropriate [command](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app)). Its now required to define:
    - A `Console Module` to interact with the platform, and print the scenario commands
    - A `Scenario Module` created with a custom name and the path for the scenario JSON file
    - A `Utility Module` to be able to exit the app.
    - Connections between `console.in` and the `.dispatcher` output (to run the scenario) and the `.control` output (to exit the platform)
    - Connections between `console.in` and the `.editor` output to be able to add and delete events, as well as saving the changes made.
    - Depending on the scenario, specific connections between the `.scenario` input and the needed outputs.


## Example 

Assume we start with the same file defined in use case #1 : `src/test/resources/Modules/Scenario/exampleScenario.json`. As you recall, this Scenario defines three events:
- Event 1: Sends the command `send1` after 1 second
- Event 2: Sends the command `send2` two seconds after (3 seconds in absolute time)
- Event 3: Sends the command `send3` 7 seconds after (10 seconds in absolute time).

They all print defined messages to the console.

Our configuration file in `src/test/resources/Modules/Scenario/ScenarioConfiguration.json` will now look like this (after adding the new connection):
```json
{
  "modules": [
    {"type": "ConsoleModule", "name": "console"},
    {"type": "UtilityModule", "name": "util"},
    {"type": "ScenarioModule", "name": "example", "path": "src/test/resources/Modules/Scenario/exampleScenario.json"}
  ],

  "connections" : [
    {
      "in" : "example.scenario",
      "out" : "console.out",
      "commands" : {
        "send1" : "console First_Event_Happened" ,
        "send2" : "console Second_Event_Happened" ,
        "send3" : "console Third_Event_Happened"
      }
    },
    {
      "in" : "console.in",
      "out": "example.dispatcher",
      "commands": {
        "run_scenario" : "dispatcher run",
        "pause_scenario" : "dispatcher pause",
        "resume_scenario" : "dispatcher resume"
      }
    },
    {
      "in" : "console.in",
      "out": "example.editor",
      "commands": {
        "add_event $EVENT $TIME" : "editor addEvent $EVENT $TIME",
        "save_same_path" : "editor toFile src/test/resources/Modules/Scenario/"
      }
    },
    {
      "in" : "console.in",
      "out" : "util.control",
      "commands" : {
        "exit" : "util exit"
      }
    }
  ]
}
```
Note that:
- Typing `addEvent` allows us to add an event to the scenario by defining its command and the time it should run
- Typing `save_same_path` will save the modified scenario to a file called `example.json` in the same folder. To understand why this is the name of the generated file see [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Module#--scenarioeditor-hardcoded-name-editor). If this command is not called, the changes to the scenario will be lost when the platform stops running

To showcase this new functionality, lets run the scenario, then add the following events, and run it again to verify they were added. Finally, we can save our new modified scenario to a JSON file.

**Events to add**:
- Event 4: Sends the command `send1` again, two seconds after the last event (12 in absolute time).
- Event 5: Sends the command `send2` again, three seconds later (15 in absolute time).

Now, running the platform with our custom configuration file:

![kC2u6KnN8M](https://user-images.githubusercontent.com/64461123/107356368-033d7300-6ad1-11eb-81a8-a55a96f35e51.gif)

We can see the new events are correctly executed. Finally, when going to the `src/test/resources/Modules/Scenario/`, we can now see a newly created file `example.json`, which contains:
```json
{
  "eventList" : [ {
    "command" : "send1",
    "executionTime" : 1000
  }, {
    "command" : "send2",
    "executionTime" : 3000
  }, {
    "command" : "send3",
    "executionTime" : 10000
  }, {
    "command" : "send1",
    "executionTime" : 12000
  }, {
    "command" : "send2",
    "executionTime" : 15000
  } ]
}
```