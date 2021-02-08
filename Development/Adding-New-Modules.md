# Adding new modules

The core of the platform are its [Modules](Modules). These give the program all the functionalities. In order, to extend the platform, is therefore necessary to create new modules for new functions of the platform.

# How to create a new module

1. In the folder `src/main/java/InfrastructureManager/Modules` create a new folder with the module's name
2. Inside the new package create the module class (extending `PlatformModule`) and a `RawData` package with the raw representation of the module (`extends ModuleConfigData`).
3. In `src/main/java/InfrastructureManager/ModuleManagement/RawData/ModuleConfigData.java` add the new raw data class as a json subtype
4. In `src/main/java/InfrastructureManager/ModuleManagement/ModuleFactory.java` add a new type to the `ModuleType` enum
5. In the raw representation add the new type as the type parameter
6. Again in the factory handle the new case in the switch expression to return a new Module