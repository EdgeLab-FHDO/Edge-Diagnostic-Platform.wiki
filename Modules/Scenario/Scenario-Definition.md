A Scenario in the platform is defined as a series of events that happen with a defined and guaranteed timing. 

# Events
According to the previous definition, a scenario can be seen simply as a list of events in which each event is described by two main characteristics:

- **Command**: The actual action the event performs (e.g. Deploy Application, Limit a node's resources, etc.). This command will be read by the platform and the action would then be executed using outputs of one or more [Modules](Modules).

- **Execution Time**: The exact time in which the event must be triggered. (This time can be absolute or relative according to many frames of reference. For example, it can be measured from the instant the scenario is executed, from the instant the platform is run, or even from the [UNIX epoch](https://en.wikipedia.org/wiki/Unix_time))

# Platform Specific Definition

For using Scenarios in the platform they are created as JSON files and follow the following model:

```json
{
  "eventList" : [
    {
      "command" : "$EVENT_1_COMMAND",
      "executionTime" : "$EVENT_1_EXEC_TIME"
    },
    {
      "command" : "$EVENT_2_COMMAND",
      "executionTime" : "$EVENT_2_EXEC_TIME"
    }, ...
  ]
}
```
Note that:
- The command of each event has to be mapped to an output command in the configuration file, under a connection definition.
- The execution time defined in the file is in milliseconds and is relative to the point in time where the scenario is executed. For modifying the scenario's timing, the [output](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Scenario-Module#--scenariodispatcher-hardcoded-name-dispatcher) in charge of running scenarios can be modified.

> In its definition, the scenario doesn't have its own name. Instead, the name is declared when defining the [module](Scenario-Module), and the scenario name will be closely related to the module's name.

# Example

Assume we have a defined scenario in a in a JSON file (located in `some/folder/scenario.json`) like :
```json
{
  "eventList" : [
    {
      "command" : "deploy_application",
      "executionTime" : 1000
    },
    {
      "command" : "update_gui",
      "executionTime" : 3000
    }
  ]
}
```
In the Configuration.json file:
```json
{
  "modules": [
    {"type": "ConsoleModule", "name": "console"},
    {"type": "ScenarioModule", "name": "example", "path": "some/folder/scenario.json"}
  ],

  "connections" : [
    {
      "in" : "example.scenario",
      "out" : "console.out",
      "commands" : {
        "deploy_application" : "console helmChartExecution" ,
        "update_gui" : "console GUIUpdateExecution" 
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
    }
  ]
}
```
After running the scenario (by typing  `run_scenario` in the terminal), the result would be:

- After 1 second, the command `deploy_application` is executed, and `helmChartExecution` is printed on the standard output.
- 2 seconds after that (Total of 3 seconds), the command `update_gui` is executed, and `GUIUpdateExecution` is printed on the standard output.

Scenarios can have all available types of events, that is, they can trigger all available outputs in all different [Modules](Modules).