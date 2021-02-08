# Using the built-in debug input

All modules (even newly created ones) come with a `ModuleDebugInput` integrated. This is added automatically to every module and provides the option of debugging inside any object belonging to a module, and routing the debug output in the configuration file to any desired platform output (like console or a file).

# Using a `ModuleDebugInput`

A model of the class is shown below:

![module_debug_input](https://user-images.githubusercontent.com/64461123/107205771-82ae4200-69fe-11eb-9bae-9b5a974b2740.png)

The class supports three levels of logging:
- DEBUG: Fine-grained informational events (useful to debug an application).
- WARN: Potentially harmful situations.
- ERROR: Error events that will prevent normal program execution, but might still allow the application to continue running.

> See [here](https://www.ibm.com/support/knowledgecenter/en/SSEP7J_10.2.2/com.ibm.swg.ba.cognos.ug_rtm_wb.10.2.2.doc/c_n30e74.html) and [here](https://www.tutorialspoint.com/log4j/log4j_logging_levels.htm) for more information on logging levels.

Each level of logging is done with a different method, but always passing a `String` containing the message to log. The string can have spaces and all defined characters. Each time a method is called, the messaged is queued and will be dequeued when `read()` is called, in a FIFO manner.

## Reading from the input

As any normal input of the platform, a `ModuleDebugInput` generates a reading to be connected in the configuration file to a certain output. It does so with a predefined command of `fromDebug $MESSAGE` with message being the head of the message queue. Also, to access the debug input of any module, the hardcoded name is `.debug`.

> The normally enforced separation by space makes an exception with input from a `.debug` input. So messages are allowed to have spaces


# Owner Module Reference

In order to gain access to the debug input of each module inside any class, a pointer to the owner module needs to be passed to all objects. To do so, all objects inside a module (except from the module itself) **must** extend the `PlatformObject` abstract class, and be passed the owner module in the constructor

![platform_object](https://user-images.githubusercontent.com/64461123/107208477-ed14b180-6a01-11eb-858c-5d1a7f98d0d4.png)

Once that is assured, in any class, the `getLogger()` method can be called to have access to the debug input.

> Inputs and outputs already extend the `PlatformObject` class, because `PlatformInput` and `PlatformOutput` extend it.


# Example

In this example, we will make the scenario module provide detailed information about its running process (start and stop) and output the debug to console.

1. In the `ScenarioDispatcher` (and because it already extends `PlatformObject`) we can get access to the logger in the `runScenario` method:

```java
private void runScenario(long startTime) throws InvalidTimeException, OwnerModuleNotSetUpException {
    this.getLogger().debug("STARTED SCENARIO: " + this.scenario.getName());
    this.ownerScenarioModule.startScenario(startTime);
}
```

2. `Scenario` also extends `PlatformObject`, so the logger is accessible in this class as well:

```java
public void stop() {
    this.pausedTime = 0L;
    this.resumedTime = 0L;
    currentIndex = 0;
    this.started = false;
    this.getRunner().exit();
    this.getLogger().debug("FINISHED SCENARIO: " + this.getName());
}
```

3. Once the changes are done, lets define a dummy scenario under `src/test/resources/Modules/Scenario/DebugExampleScenario.json` :

```json
{
  "eventList" : [
    {
      "command" : "command_1",
      "executionTime" : 1000
    },
    {
      "command" : "command_2",
      "executionTime" : 3000
    },
    {
      "command" : "command_3",
      "executionTime" : 10000
    }
  ]
}
```

4. Finally, lets create a configuration file:

```json
{
  "modules": [
    {"type": "ConsoleModule", "name": "console"},
    {"type": "ScenarioModule", 
      "name": "example", 
      "path": "src/test/resources/Modules/Scenario/DebugExampleScenario.json"},
    {"type": "UtilityModule", "name": "util"}
  ],

  "connections" : [
    {
      "in" : "example.scenario",
      "out" : "console.out",
      "commands" : {
        "command_1" : "console command_1_action" ,
        "command_2" : "console command_2_action" ,
        "command_3" : "console command_3_action"
      }
    },
    {
      "in" : "console.in",
      "out" : "util.control",
      "commands" : {
        "exit" : "util exit"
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
      "in" : "example.debug",
      "out" : "console.out",
      "commands" : {
        "fromDebug $message": "console $message"
      }
    }
  ]
}
```

5. The debug input prints the information to console, when running the platform and the scenario:

![fYJVg6go5c](https://user-images.githubusercontent.com/64461123/107215689-f0149f80-6a0b-11eb-8520-fe50fcc33c7c.gif)



