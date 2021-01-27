# Installation

There is no installation needed to run to the platform, because it is developed as a [Gradle](https://docs.gradle.org/6.6/userguide/userguide.html) project. 

This means the source code comes with a `gradlew` wrapper that runs gradle even if not installed in your system

The only thing needed to be able to run is to clone the complete repo in any folder you can then access through a command line terminal.

# Configuration

Before running, the platform needs to be configured, specifically two things need to be defined:
1.	Modules of the infrastructure manager to be used.
2.	Connections between them and the commands which each input sends to its connected outputs.

The platform works by having [modules](Modules/Modules.md) of different defined types, that encapsulate certain functionality (a RESTModule for example, has the necessary inputs and outputs to deal with incoming and outgoing HTTP requests) and connecting them together via commands. These commands are read like a "dictionary" in the sense that a defined command in the input, maps to another command being sent to the output.

Its also important to understand that the platform runs a different thread for each of the defined module inputs and their connections.

By default the platform reads the `/src/main/resources/Configuration.json` file where all of this is specified. Therefore, to create custom configurations for specific use cases there are two options:

1. Modify the `/src/main/resources/Configuration.json` file
2. Create a new configuration `.json` file somewhere and pass the path as an argument when running the platform (See [below](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app))

Whatever option you choose, the configuration file has to contain the following information:

## Modules

In the `modules` section, the different [modules](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Basics#modules) of the platform are defined. The basic definition of a module looks like this:

```json
{"type": "ConsoleModule","name": "console"}
```
- The `type` parameter is to be filled with one the defined [module types](Modules/Modules.md).

- The `name` parameter just gives the defined module a unique name, which will help in the next configuration steps to be able to refer to a specific module.

- Most modules, have more configurable parameters like `port` or `address` among others. The specific way to define each module can be seen in the [Modules](Modules/Modules.md) section. Just to see an example, a [Match Making Module](Modules/Match-Making-Module.md) would be defined like:

```json
 {"type" :  "MatchMakingModule", "name":  "mm", "matchMakerType":  "RANDOM"}
```
> Is important to mention that is highly recommended that there always is at least a `ConsoleModule` called `console` and a [`UtilityModule`](Modules/Utility-Module.md) defined. This helps to have at least a way to interact with the platform (via console) and to be able to start more modules and exit the platform (specially if *autostart* feature is [turned off](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app)).

## Connections

Once the module definition is done, the other necessary configuration is the connection definition.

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
- The `"in"` field contains the name of the input. See note below
- The `"out"` field contains the name of the output. See note below
- The `commands` field contains the commands that will be exchanged between input and output.

This way of defining connections allow for modularity and independence, allowing for example to have multiple outputs of the same type for a given input, or two inputs that send the same command to different outputs.

> Inputs and outputs are integrated into the modules. Therefore, their names are hardcoded inside the modules. This means, the name always follows the following pattern : `$MODULE_NAME.$HARDCODED_NAME`. To see how to refer to each input or output, refer to the wiki page specific to each module.

### Commands

Like mentioned before, a command element, is defined by pair of [command, response]. This means, which command in the input maps to which driving command (response) in the output.

For example, a command definition like the following:
```json
"exit" : "util exit"
```
means that whenever the defined input produces a reading equal to "`exit`", the command "`util exit`" will be sent to the defined output (In this particular case, it will be used to drive an output of the [ModuleController type]() inside a [`Utility Module`](Modules/Utility-Module.md)).

In order to know which commands to map, for which outputs, refer to the *Commands* section under each of the Outputs in the specific module wiki page. Also, have in mind that some input types have pre-defined commands that they produce automatically and also would need to be mapped when using them.

#### **Parameter mapping**

For output commands requiring parameters, these can also be defined in the command definition. 

For example, when using a [Utility Module](Modules/Utility-Module.md), its `.control` output, requires the parameter `$MODULE_NAME` for its `pauseModule` command. In the command definition, parameters can be set to be copied from the input command, by using the "$" symbol : 

```json
"pause $MODULE_NAME" : "util pauseModule $MODULE_NAME"
```
In this case, whatever comes after "pause" (and the next whitespace) will be copied as the `$MODULE_NAME`.

Its also possible to pass "hard-coded" parameters to the outputs in the command definition:

```json
"pause rest" : "util pauseModule rest"
```
In this case, no parameter is expected in the input because the parameter `rest` is already hardcoded.

Finally, is important to know that a separation by a space is enforced while reading the command. This is important to know how to define parameters that should be copied and also for the name of the input commands.S Based on this, the following examples will **not** be valid commands:
- `pause module $module_name`
- `pause_module($module_name)`
- `pause_module $module name`
- Among others

> There are exceptions to the enforced separation by space. When connecting a [Debug Input](Modules/Debug-Input.md) from any module to any output for example, the message is passed with spaces, but the mapping is done assuming everything is part of the message. In other words, this:
> ```json
>  {
>        "in" : "console.debug",
>        "out" : "console.out",
>        "commands" : {
>          "fromDebug $message" : "console $message"
>        }
>  }
>  ```
> Will work correctly event if `$message` contains spaces.

## Example Configuration

It should be clear that the configuration file varies depending on the use case of the platform. However, in order to provide a clear view of all previously explained concepts and constraints, here is an example of a very basic configuration file:
 ```json
{
  "modules": [
    {"type": "ConsoleModule", "name": "console"},
    {"type": "UtilityModule", "name": "util"}
  ],

  "connections" : [
    {
      "in" : "console.in",
      "out" : "console.out",
      "commands" : {
        "print $param" : "console $param"
      }
    },
    {
      "in" : "console.in",
      "out" : "util.control",
      "commands" : {
        "exitPlatform" : "util exit"
      }
    }
  ]
}
 ```
With this example configuration, the platform will accept the defined commands in the console input and print the defined response in the standard output. So, when `print someString` is typed into the console, `someString` is printed out. Finally, when the command `exitPlatform` is typed in, the application would end.

# Running the app

As mentioned before, the platform is developed as a [Gradle](https://docs.gradle.org/6.6/userguide/userguide.html) project, therefore making it very simple to run, and not depending on any third party installs.

Once the configuration file is defined as explained in the last section, to run the platform follow these steps:

1. Open a Terminal (For example CMD or Powershell in Windows or Terminal in Linux).
2. Navigate to the folder where the source code is located (where the `build.gradle` file is located).
3. Depending on the way you want to run the platform, the "run" command can be defined differently:
   1. **Running with no arguments**: By doing this, the platform is configured from the default configuration file (located in `/src/main/resources/Configuration.json`) and *autostart* is enabled. This means, all modules defined in the configuration file, will be started automatically and be ready to use immediately. In this case, to run the platform:
   
      ```shell
      ./gradlew --console=plain run
      ```

      If you are on Windows:

      ```bat
      .\gradlew --console=plain run
      ``` 
   2. **Running with custom configuration file** : Having a custom configuration file located in `<PATH>`. The run command now has to include the `-c` flag (short for custom) and the custom path should follow it:
      ```bat
      .\gradlew --console=plain run --args="-c <PATH>"
      ```
   3. **Running without autostart**: In order to turn off the *autostart* function, the argument `--autostart=false` needs to be passed to the platform. **Important:** When this is done, the platform will initialize just a ConsoleModule called "console", a module instance of this type and name **should** be in the configuration file.
      ```bat
      .\gradlew --console=plain run --args="--autostart=false"
      ```
   4. **Running without autostart and a custom config file**: In this case, the arguments shown above in 2 and 3 are combined in any way (separated by a space). The only thing important is that the custom `<PATH>` should always follow the `-c` flag
      ```bat
      .\gradlew --console=plain run --args="--autostart=false -c <PATH>"
      ```

The application should run, and start asking for an input command. This can be a command defined in the configuration file, under any of the connections for the `.input` of a [ConsoleModule](Modules/Console-Module.md) with name.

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
To finish execution, the command defined to go to the `.control` output in a [`UtilityModule`](Modules/Utility-Module.md) in the configuration file is typed into the console. 

For example, if in the configuration file:
```json
{
  "in" : "console.in",
  "out" : "util.control",
  "commands" : {
    "exit" : "util exit"
  }
}
```
Typing `exit`, finishes the app's execution:

![EjNcWHVTN3](https://user-images.githubusercontent.com/64461123/105989484-7d1d3780-60a1-11eb-9008-02228d847315.gif)
