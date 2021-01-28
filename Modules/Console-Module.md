# <MODULE NAME>

The console module, provides the necessary inputs and outputs to interact with the console (terminal), which means read from standard input and print to the standard output.

To [configure](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#modules) a module of this type in the configuration file:

```json
{"type": "ConsoleModule", "name": "$NAME"}
```
where
- `$NAME`: Is a custom name for the module given by the user.

> The name of the module given by the `name` parameter, will also determine the way to refer to inputs and outputs of this particular module (which have hardcoded names). So if an inputs is hardcoded as `.in`, in a module with name `example`, then to refer to that input: `example.in`

# Inputs and Outputs

It provides the following inputs :

- A `DebugInput`: This type of input is present in all modules, and serves for delivering debug messages from the internal functionalities of the platform. For more information see the [wiki page](Debug-Input).
- `ConsoleInput`: Reads from the system’s standard input.

and the following outputs:
- `ConsoleOutput`: Prints to the system’s standard output.

Inputs and outputs modules are named in a hardcoded way. This is important to remember while configuring the platform to create the [connections](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#connections). In the case of this particular module, the IOs are named in the following way:

Type | Role | Hardcoded Name
---|---|---
`DebugInput`| Input | `.debug`
`ConsoleInput`| Input | `.in`
`ConsoleOutput`| Output | `.out`


## **Inputs**

In this section the input types that are included within this module and their functionalities are explained.

### - `DebugInput` (hardcoded name: `.debug`)

As mentioned before, this type of input is common to all modules.
For information regarding the functionalities it provides and its predefined commands, see the [DebugInput](Debug-Input) page.

<!-- FOR EACH MODULE WILL READ DIFFERENT THINGS, STILL NOT DONE IN PLATFORM CODE -->

### - `ConsoleInput` (hardcoded name: `.in`)

An input of this type, allows the platform to read commands from the standard input in the machine (terminal).

An input of this type is required for:
- Interactions between user and platform in any way.


## **Outputs**

In this section the output types that are included within this module and their functionalities are explained. Also, the commands use to drive them are shown and explained.

### - `ConsoleOutput` (hardcoded name: `.out`)

This type of output is used for printing in the machine's standard output (Terminal).

It provides the following functionalities:
- Printing to console

#### **Driving Commands**

In order to drive an output of this type, the following commands need to be used:

- `console $PARAMETER`: When receiving this command, the output will print whatever is in `$PARAMETER` to the standard output.
  
    > If more that one parameter is passed, it will print all separated by spaces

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
      "out" : "console.out",
      "commands" : {
        "test $param" : "console $param"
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
- We are declaring a `ConsoleModule` called "console" and an [`UtilityModule`](Utility-Module) called "util"
- The utility module is used to be able to exit the platform's execution
- We are then connecting the console input (`.in`) with its output (`.out`). We do this using just a command `test $param`. The way the command is defined, whenever we type `test` followed by a parameter in the standard input, the same parameter will be printed out to STDOUT.
- We are also connecting console input with the utility module's `.control` output. This means, whenever we type `exit` in the console input, the program will exit.

1. Once configured we can [run](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app) the platform using the default command (Default path and *autostart* enabled)

![7joFDGgVJQ](https://user-images.githubusercontent.com/64461123/106148891-e53f4c80-6179-11eb-945a-9110ed5501a3.gif)

As we could see, typing
```
test example
```
results in the following printed out to the console:
```
example
```


Also, typing
```
exit
```
Finishes the program.