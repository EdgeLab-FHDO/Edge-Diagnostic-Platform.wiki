# How does the platform read and create Modules?

The platform is configured using a JSON configuration file as can be seen in [this page](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#configuration).

In order to configure the platform based on the information of that file, the following definitions are needed:
1. Modules of the infrastructure manager to be used.
2. Connections between them and the commands which each input sends to its connected outputs.

Below, the process that the platform uses to create Modules and connect them from the information in the configuration file is explained.

1. The path of the configuration file is read. This can be the default path `src/main/resources/Configuration.json` or a path specified using console arguments while running ([See here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app))

2. This path is passed to the instance of `Master`, via its `configure` method. This, in turn, creates an object of type `ModuleManagerConfigurator` and passes the path to it.

3. The `ModuleManagerConfigurator`, using an `ObjectMapper` object (from [Jackson](https://fasterxml.github.io/jackson-databind/javadoc/2.7/com/fasterxml/jackson/databind/ObjectMapper.html)), reads the data in the configuration file and deserialize it into a POJO (Plain Old Java Object) of type `ModulesConfigurationFileData` and passes it to a `ModuleManager` in charge of creating and connecting the modules

4. The `ModulesConfigurationFileData` object, as seen below, has a list of `ModuleConfigData` objects. These are the raw data representation of each module. (Raw data in the sense, that the classes represent what is seen in the config file)

    ![modules_configuration_file_data](https://user-images.githubusercontent.com/64461123/107196544-0bbf7c00-69f3-11eb-8a5c-9dcfadcce0d0.png)


5. Each module has a raw data class that `extends` `ModuleConfigData`. This determines the fields in the JSON file. If working correctly, each "module" object in the JSON is mapped into a real java object of the appropriate raw class based on the fields it has. As an example, some of the classes are shown below:

    ![example_module_config_data_inheritance](https://user-images.githubusercontent.com/64461123/107196551-0eba6c80-69f3-11eb-8e64-ea9f8e687416.png)

6. The `ModuleFactory` reads the raw data and, based on its `type` field, creates the appropriate module, as well as calls its `configure` method with the required information to configure each module.

7. After the modules are created by the factory, the `ModuleManager`, call the `connectModule` method of a `ModuleConnector` object, to connect each module. This means, reading the raw connection data, and creating a `Connection` object for each of the modules inputs. Finally these are send to the module using the `addConnection` method.