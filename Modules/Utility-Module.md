# Utility Module

This module provides outputs that provide access to internal utilities of the platform. This includes control over the platform's execution, as well as control over other modules. It also provides the output to generate a file.

To [configure](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#modules) a module of this type in the configuration file:

```json
{"type": "UtilityModule", "name": "$NAME"}
```
where
- `$NAME`: Is a custom name for the module given by the user

> The name of the module given by the `name` parameter, will also determine the way to refer to inputs and outputs of this particular module (which have hardcoded names). So if an inputs is hardcoded as `.in`, in a module with name `example`, then to refer to that input: `example.in`

# Inputs and Outputs

It provides the following inputs :

- A `DebugInput`: This type of input is present in all modules, and serves for delivering debug messages from the internal functionalities of the platform. For more information see the [wiki page](Debug-Input).

and the following outputs:
- `ModuleController`: Provides control over other modules and over the execution of the platform itself
- `FileOutput`: Allows to output content into a file

Inputs and outputs modules are named in a hardcoded way. This is important to remember while configuring the platform to create the [connections](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#connections). In the case of this particular module, the IOs are named in the following way:

Type | Role | Hardcoded Name
---|---|---
`DebugInput`| Input | `.debug`
`ModuleController`| Output | `.control`
`FileOutput`| Output | `.fileOut`



## **Inputs**

In this section the input types that are included within this module and their functionalities are explained.

### - `DebugInput` (hardcoded name: `.debug`)

As mentioned before, this type of input is common to all modules.
For information regarding the functionalities it provides and its predefined commands, see the [DebugInput](Debug-Input) page.

<!-- FOR EACH MODULE WILL READ DIFFERENT THINGS, STILL NOT DONE IN PLATFORM CODE -->

## **Outputs**

In this section the output types that are included within this module and their functionalities are explained. Also, the commands use to drive them are shown and explained.

### - `ModuleController` (hardcoded name: `.control`)

This type of output is used for controlling the deployment of the different modules as well as for exiting the platform.

It provides the following functionalities:
- Exit the platform's execution
- Start Modules
- Stop Modules
- Pause / Resume Modules

#### **Driving Commands**

In order to drive an output of this type, the following commands need to be used:

- `util exit`: Stops all running modules and exits the platform safely
- `util startModule $MODULE_NAME`: Starts the module which has its name defined as `$MODULE_NAME`
- `util pauseModule $MODULE_NAME`: Stops the module which has its name defined as `$MODULE_NAME`
- `util resumeModule $MODULE_NAME`: Resumes the paused module which has its name defined as `$MODULE_NAME`
- `util stopModule $MODULE_NAME`: Pauses the module which has its name defined as `$MODULE_NAME`
- `util pauseAllModules`: Pauses all running modules
- `util resumeAllModules`: Resumes all paused modules

> By default, the platform performs an ["autostart"](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app) for all declared modules, this means all modules are started automatically so the `startModule` command in this case, although valid, is not required.

### - `FileOutput` (hardcoded name: `.fileOut`)

This type of output is used for creating and writing in a file.

It provides the following functionalities:
- Creating a file with a desired encoding and content.
- Appending content to an existing file

#### **Driving Commands**

In order to drive an output of this type, the following commands need to be used:

- `file_out encoding $ENCODING_NAME`: Sets the encoding of the file creator to an specific one given by `$ENCODING`. This parameter should be the canonical name (as defined for java.nio API) or an alias of one of the [supported encodings](https://docs.oracle.com/en/java/javase/12/intl/supported-encodings.html#GUID-187BA718-195F-4C39-B0D5-F3FDF02C7205). If this command is not used, the `FileOutput` will have UTF-8 encoding by default.

- `file_out create $PATH $CONTENT`: Creates (or overwrites if existing) a file.
    - `$PATH`: Is the path where the file will be created (including filename and extension)
    - `$CONTENT`: Is the content to put on the file. It can include spaces and special characters and should always be last in the command

- `file_out append $PATH $CONTENT`: Similar to the `create` command but appends to a file instead of overwriting. (If no file exists, still will create one)


# Example of usage

To understand the use of the different inputs and outputs of this module, see the following example:

1. We will need to [configure](../Using-the-platform) the platform. For this, in this case we will modify the file at `src/main/resources/Configuration.json` in the following way:
   
```json
{
  "modules": [
    {"type": "ConsoleModule", "name": "console"},
    {"type": "UtilityModule", "name": "util"}
  ],

  "connections" : [
    {
      "in" : "console.in",
      "out" : "util.control",
      "commands" : {
        "exit" : "util exit"
      }
    },
    {
      "in" : "console.in",
      "out" : "util.fileOut",
      "commands" : {
        "create_file $path $content": "file_out create $path $content"
      }
    }
  ]
}
```
Note that:
- In the example we are showing the connection between a `ConsoleInput` module called "console" and a `UtilityModule` called "util"
- We are connecting the console input with the `control` output in a way that when `exit` is typed, the output will be activated and the program will exit.
- We are also connecting the console input with the `.fileOut` output. When `create_file $path $content` is typed into the console, a file will be created in `$path` with content `$content`

2. Once configured we can [run](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app) the platform using the default command (Default path and *autostart* enabled)

![0p9XACig30](https://user-images.githubusercontent.com/64461123/106158249-d65d9780-6183-11eb-80da-c56e01a613ee.gif)

As we could see, first we typed:
```
create_file testFile.txt test
```
This created a file in the repository root called `testFile.txt` and inside the file wrote "test". We verify this at the end when we call `type testFile.txt` (Similar to `cat` in linux) and see that the file exist and its content is
```
test
```

Also, the `.control` output was used in the sense that typing
```
exit
```
Stopped the program.
