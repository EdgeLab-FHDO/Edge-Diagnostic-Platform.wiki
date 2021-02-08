# Adding new modules

The core of the platform are its [Modules](Modules). These give the program all the functionalities. In order, to extend the platform, is therefore necessary to create new modules for new functions of the platform.

# Before

Before creating a new module, is good to understand [how the platform reads them](Creating-Modules) from the configuration file. This will make creation process more intuitive.

# How to create a new module

1. In the folder `src/main/java/InfrastructureManager/Modules` create a new folder with the module's name
2. Inside the new package create the module class (extending `PlatformModule`) and a `RawData` package with the raw representation of the module (`extends ModuleConfigData`).
3. In the new module class, implement the `configure` method, this accepts an object of `ModuleConfigData` and normally casts it to the module's specific raw data type to then extract the required information for configuring the module. Inside use the `setName` method to configure the module's name.
4. Also inside `configure`, use the `setInputs` and `setOutputs` methods to create the inputs and outputs of the module with the data and passing the defined hardcoded name as well as the module as owner module.  
5. In `src/main/java/InfrastructureManager/ModuleManagement/RawData/ModuleConfigData.java` add the new raw data class as a json subtype
6. In `src/main/java/InfrastructureManager/ModuleManagement/ModuleFactory.java` add a new type to the `ModuleType` enum and handle the new case in the switch expression to return a module of the new type
7. In the raw representation add the new type as value for the `type` parameter.

> Note that in step #4, only the required inputs and outputs should be set. The [`DebugInput`](Using-debug-input) that comes with every module is added automatically in the background.

# Example

In this example we will create a module called `ExampleModule` that has the following characteristics:

information | type | description
--- | --- |---
name | `String` | Name of the module
port | `int` | Port number, used somewhere inside the module

Also, just for showing how to add IOs we will add one console input and one console output.

Is clear then, that given the needed data, the module in the configuration file (with random example values) will look like:
```json
{"type" : "ExampleModule", "name" : "aName", "port" : 1234}
```

## Steps

1. In the `Modules` folder, we create a new package with the name `Example`

    ![image](https://user-images.githubusercontent.com/64461123/107199163-5b537700-69f6-11eb-8570-4f9196849c5b.png)

2. We create a `RawData` folder, and inside the class `ExampleModuleConfigData` that extends `ModuleConfigData` and represents the module in the config file (has a name and a port):

    ```java
    package InfrastructureManager.Modules.Example.RawData;

    import InfrastructureManager.ModuleManagement.RawData.ModuleConfigData;
    import com.fasterxml.jackson.annotation.JsonProperty;

    public class ExampleModuleConfigData extends ModuleConfigData {

        private final int port;

        public ExampleModuleConfigData(@JsonProperty("name") String name,
                                    @JsonProperty("port") int port) {
            super(name);
            this.port = port;
        }

        public int getPort() {
            return port;
        }
    }
    ```
    We also create a `ExampleModule` class that extends `PlatformModule`:

    ```java
    package InfrastructureManager.Modules.Example;

    import InfrastructureManager.ModuleManagement.PlatformModule;
    import InfrastructureManager.ModuleManagement.RawData.ModuleConfigData;

    public class ExampleModule extends PlatformModule {
        
        public ExampleModule() {
            super();
        }

        @Override
        public void configure(ModuleConfigData data) {
            
        }
    }
    ```
3. We implement the `configure` method in the `ExampleModule` to extract the needed information and set the name

    ```java
    @Override
    public void configure(ModuleConfigData data) {
        ExampleModuleConfigData castedData = (ExampleModuleConfigData) data;
        String name = castedData.getName();
        int port = castedData.getPort(); //To use somewhere
        setName(name);
    }
    ```
4. Inside the `configure` method, we also setup the inputs and output of the module

    ```java
    public void configure(ModuleConfigData data) {
        ExampleModuleConfigData castedData = (ExampleModuleConfigData) data;
        String name = castedData.getName();
        int port = castedData.getPort(); //To use somewhere
        setName(name);
        setInputs(new ConsoleInput(this, name + ".in"));
        setOutputs(new ConsoleOutput(this, name + ".out"));
    }
    ```

5. In `src/main/java/InfrastructureManager/ModuleManagement/RawData/ModuleConfigData.java` we add the new raw data subtype

    ```java
    @JsonSubTypes.Type(value = ExampleModuleConfigData.class, name = "ExampleModule")
    ```

6. In `src/main/java/InfrastructureManager/ModuleManagement/ModuleFactory.java`  we add a new type:

    ```java
    public class ModuleFactory {

        public enum ModuleType {DEFAULT, CONSOLE, UTILITY, SCENARIO, REST, ADVANTEDGE,
            REMOTE_EXEC, MATCH_MAKING_RANDOM, MATCH_MAKING_NAIVE, MATCH_MAKING_SCORE_BASED,
            NETWORK_STRUCTURE, EXAMPLE_MODULE}

        public PlatformModule create(ModuleConfigData data) throws ModuleNotDefinedException {

            PlatformModule result = switch (data.getType()) {
                case CONSOLE -> new ConsoleModule();
                case UTILITY -> new UtilityModule();
                case SCENARIO -> new ScenarioModule();
                case REST -> new RESTModule();
                case ADVANTEDGE -> new AdvantEdgeModule();
                case REMOTE_EXEC -> new RemoteExecutionModule();
                case MATCH_MAKING_RANDOM -> new MatchMakingRandomModule();
                case MATCH_MAKING_NAIVE -> new MatchMakingNaiveModule();
                case MATCH_MAKING_SCORE_BASED -> new MatchMakingScoreBasedModule();
                case NETWORK_STRUCTURE -> new NetworkModule();
                case EXAMPLE_MODULE -> new ExampleModule(); //NEW
                default -> throw new ModuleNotDefinedException("The module type for module" + data.getName() + "is not defined");
            };
            result.configure(data);
            return result;
        }
    }
    ```

7. Back to `ExampleModuleConfigData`, we add the new defined type as value for `type`:

    ```java
    public class ExampleModuleConfigData extends ModuleConfigData {

        private final int port;

        public ExampleModuleConfigData(@JsonProperty("name") String name,
                                    @JsonProperty("port") int port) {
            super(name);
            this.type = ModuleType.EXAMPLE_MODULE;
            this.port = port;
        }

        public int getPort() {
            return port;
        }
    }
    ```

## Test

Now to test the new module, we can use the following configuration file:
```json
{
  "modules": [
    {"type": "ExampleModule", "name": "example"},
    {"type": "UtilityModule", "name": "util"}
  ],

  "connections" : [
    {
      "in" : "example.in",
      "out" : "example.out",
      "commands" : {
        "test $param" : "console $param"
      }
    },
    {
      "in" : "example.in",
      "out" : "util.control",
      "commands" : {
        "exit" : "util exit"
      }
    }
  ]
}
```

When running the platform , we see the new module works:

![x2Po3cBMtC](https://user-images.githubusercontent.com/64461123/107202806-e6367080-69fa-11eb-9d40-84d81df8304a.gif)