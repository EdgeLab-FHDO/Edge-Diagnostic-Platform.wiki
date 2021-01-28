# <MODULE NAME>

<!-- SHORT DESCRIPTION OF FUNCTIONALITY -->

To [configure](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#modules) a module of this type in the configuration file:

```json

```
where
- `$NAME`: Is a custom name for the module given by the user
- `<PARAM2>`:
- `<PARAM3>`:

> The name of the module given by the `name` parameter, will also determine the way to refer to inputs and outputs of this particular module (which have hardcoded names). So if an inputs is hardcoded as `.in`, in a module with name `example`, then to refer to that input: `example.in`

# Inputs and Outputs

It provides the following inputs :

- A `DebugInput`: This type of input is present in all modules, and serves for delivering debug messages from the internal functionalities of the platform. For more information see the [wiki page](Debug-Input).
- `<INPUT1>`

and the following outputs:
- `<OUTPUT1>`
- `<OUTPUT2>`

Inputs and outputs modules are named in a hardcoded way. This is important to remember while configuring the platform to create the [connections](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#connections). In the case of this particular module, the IOs are named in the following way:

Type | Role | Hardcoded Name
---|---|---
`DebugInput`| Input | `.debug`
`<INPUT1>`| Input | `<INPUT1_NAME>`
`<OUTPUT1>`| Output | `<OUTPUT1_NAME>`
`<OUTPUT2>`| Output | `<OUTPUT2_NAME>`



## **Inputs**

In this section the input types that are included within this module and their functionalities are explained.

### - `DebugInput` (hardcoded name: `.debug`)

As mentioned before, this type of input is common to all modules.
For information regarding the functionalities it provides and its predefined commands, see the [DebugInput](Debug-Input) page.

<!-- FOR EACH MODULE WILL READ DIFFERENT THINGS, STILL NOT DONE IN PLATFORM CODE -->

### - `<INPUT1>` (hardcoded name: `<INPUT1_NAME>`)

<!-- SHORT DESCRIPTION OF INPUT -->

#### **Predefined Commands**

<!-- PREDEFINED COMMANDS -->


## **Outputs**

In this section the output types that are included within this module and their functionalities are explained. Also, the commands use to drive them are shown and explained.

### - `<OUTPUT1>` (hardcoded name: `<OUTPUT1_NAME>`)

This type of output is used for <!-- FUNCTIONALITY DESCRIPTION-->.

It provides the following functionalities:
<!-- FUNCTIONALITY LIST -->

#### **Driving Commands**

In order to drive an output of this type, the following commands need to be used:

<!-- COMMANDS LIST -->

### - `<OUTPUT2>` (hardcoded name: `<OUTPUT2_NAME>`)

This type of output is used for <!-- FUNCTIONALITY DESCRIPTION-->.

It provides the following functionalities:
<!-- FUNCTIONALITY LIST -->

#### **Driving Commands**

In order to drive an output of this type, the following commands need to be used:

<!-- COMMANDS LIST -->


# Example of usage

To understand the use of the different inputs and outputs of this module, see the following example:

1. We will need to [configure](../Using-the-platform) the platform. For this, in this case we will modify the file at `src/main/resources/Configuration.json` in the following way:
   
```json

```

<!-- EXPLANATION ABOUT CONNECTIONS AND COMMANDS -->

2. Once configured we can [run](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app) the platform using the default command (Default path and *autostart* enabled)

<!-- GIF SHOWING THINGS -->

As we could see, <!-- EXPLAINED WHAT HAPPENED IN GIF -->

