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



