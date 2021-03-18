# Deploying the Platform as a docker container

The latest version of the platform is available as a docker image to facilitate deployment

## Before running

### REST Port
The docker image is configured to expose port 4567 for REST Modules in the platform, so if your configuration uses one, make sure to define it in this port.

### File reading and writing
If your deployment requires any type of file reading (Custom configuration or scenario files) or you need access to some file output, the container should be run with mounted volumes. For this, is required that you create at least three folders with the following suggested names:
- `Configurations/`
- `Scenarios/`
- `FileOutput/`

In the first two, put all the configuration and scenario files that you deployment requires. The third one will be used to access files created by the platform. The process for passing this folders into the platform is explained below. **Be aware that if no folder is mounted, the platform will not have access to any Scenario files, would only run with default Configuration and you will not have access to any file output of the platform**

>When configuring Scenarios and FileOutputs, have in mind that the paths you use are in the context of the container. So for example, using the structure above, a Scenario module will be declared as:
>```json
>{"type": "ScenarioModule", "name": "dummy", "path": "Scenarios/dummy.json"},
>```
>Because the `Scenarios` folder is mounted with the same name, in the same directory as the platform


## Running the platform

In order to run the platform as a docker container, follow these steps:

1. Pull the image from DockerHub
```
docker pull edgelabfh/edge-diagnostic-platform:0.5
```

2. Verify that the image is pulled by running `docker image ls`. You should see an entry like this one in your images list
```
REPOSITORY                           TAG       IMAGE ID       CREATED          SIZE
edgelabfh/edge-diagnostic-platform   0.5       4d8461e1e274   21 minutes ago   225MB
```

3. To run the image, different parameters should be used according to what is required:
   
**Running with no arguments**: By doing this, the platform is configured from the default configuration file (located in `/src/main/resources/Configuration.json`) and *autostart* is enabled. This means, all modules defined in the configuration file, will be started automatically and be ready to use immediately. In this case, to run the platform:
```
docker run -it -p <HOST_PORT>:4567 -v <SOME_PATH>/Scenarios:/EdgeDiagnostics/Scenarios -v <SOME_PATH>/FileOutput:/EdgeDiagnostics/FileOutput --name <CONTAINER_NAME> edgelabfh/edge-diagnostic-platform:0.5
```
- `<HOST_PORT>`: Port in the machine where the REST Module would be exposed
- `<CONTAINER_NAME>`: Can be any meaningful name you want to give the container
- In this case, the folder `Scenarios` will be available for the platform to read and the folder `FileOutput` will be available for you to get the file outputs of the platform.

**Running with custom configuration file** : Having a custom configuration file located in `<SOME_PATH>/Configurations/CustomConfig.json`. Apart from now additonally needing to mount the `Configurations` folder, the container should be run passing the same arguments as explained [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app) . In this case has to include the `-c` flag (short for custom) and the custom path (from container context) should follow it:

```
docker run -it -p <HOST_PORT>:4567 -v <SOME_PATH>/Scenarios:/EdgeDiagnostics/Scenarios -v <SOME_PATH>/Configurations:/EdgeDiagnostics/Configurations -v <SOME_PATH>/FileOutput:/EdgeDiagnostics/FileOutput --name <CONTAINER_NAME> edgelabfh/edge-diagnostic-platform:0.5 -c Configurations/CustomConfig.json
```

**Running without autostart**: In order to turn off the *autostart* function, the argument `--autostart=false` needs to be passed to the platform. **Important:** When this is done, the platform will initialize just a ConsoleModule called "console", a module instance of this type and name **should** be in the configuration file.
```
docker run -it -p <HOST_PORT>:4567 -v <SOME_PATH>/Scenarios:/EdgeDiagnostics/Scenarios -v <SOME_PATH>/FileOutput:/EdgeDiagnostics/FileOutput --name <CONTAINER_NAME> edgelabfh/edge-diagnostic-platform:0.5 --autostart=false
```

**Running without autostart and a custom config file**: In this case, the arguments shown above are combined in any way (separated by a space). The only thing important is that the custom configuration's path should always follow the `-c` flag
```
docker run -it -p <HOST_PORT>:4567 -v <SOME_PATH>/Scenarios:/EdgeDiagnostics/Scenarios -v <SOME_PATH>/Configurations:/EdgeDiagnostics/Configurations -v <SOME_PATH>/FileOutput:/EdgeDiagnostics/FileOutput --name <CONTAINER_NAME> edgelabfh/edge-diagnostic-platform:0.5 --autostart=false -c Configurations/CustomConfig.json
```

## Example

To showcase volume mounting and custom configuration of the image, the following example is provided:

In this example, we are going to deploy the platform with a custom configuration file that will declare:
- A ConsoleModule for interaction
- A ScenarioModule for executing a Scenario called `test_scenario`
- A UtilityModule for control and access to file output

The test scenario will be similar to the one showed [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Running-Scenarios) but in addition to printing to console, the messages will be put into a file.

## Steps

1. We create a directory to work on. For example `DockerTest/`

```
mkdir DockerTest
```
2. Inside the new directory, create 3 folders `Configurations/`, `Scenarios/`, `FileOutput/`

```
mkdir Configurations Scenarios FileOutput
```
3. Inside the configurations folder, create a new `ExampleConfig.json` file containing:

```json
{
    "modules": [
      {"type": "ConsoleModule", "name": "console"},
      {"type": "UtilityModule", "name": "util"},
      {"type": "ScenarioModule", "name": "example", "path": "Scenarios/test_scenario.json"}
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
        "out": "example.dispatcher",
        "commands": {
          "run_scenario" : "dispatcher run",
          "pause_scenario" : "dispatcher pause",
          "resume_scenario" : "dispatcher resume"
        }
      },
      {
        "in" : "example.scenario",
        "out" : "util.fileOut",
        "commands" : {
          "send1" : "file_out append FileOutput/output.txt First Event Happened" ,
          "send2" : "file_out append FileOutput/output.txt Second Event Happened" ,
          "send3" : "file_out append FileOutput/output.txt Third Event Happened"
        }
      },
      {
        "in" : "example.scenario",
        "out" : "console.out",
        "commands" : {
          "send1" : "console First_Event_Happened" ,
          "send2" : "console Second_Event_Happened" ,
          "send3" : "console Third_Event_Happened"
        }
      }
    ]
}
```
Note that:
- The Scenario file will be loaded from `Scenarios/test_scenario.json`
- The file output will save an `output.txt` file inside the `FileOutput` folder
4. Inside the `Scenarios` folder create `test_scenario.json`:

```
{
    "eventList" : [
      {
        "command" : "send1",
        "executionTime" : 1000
      },
      {
        "command" : "send2",
        "executionTime" : 3000
      },
      {
        "command" : "send3",
        "executionTime" : 10000
      }
    ]
  }
```

By now, your folder structure should look like:
```
DockerTest
├───Configurations
│       ExampleConfig.json
├───FileOutput
└───Scenarios
        test_scenario.json
```

5. Pull the image from dockerhub and verify it is on your local docker cache

```
docker pull edgelabfh/edge-diagnostic-platform:0.5
```

6. Run the platform, while mounting the folders you created:

```
docker run -it -v %cd%\Scenarios:/EdgeDiagnostics/Scenarios -v %cd%\Configurations:/EdgeDiagnostics/Configurations -v %cd%\FileOutput:/EdgeDiagnostics/FileOutput --name platform_test edgelabfh/edge-diagnostic-platform:0.5 -c Configurations/ExampleConfig.json
```
Note that:
- Because no REST Module is used, there is no need to map the port 4567
- The example was made in a windows machine, therefore `%cd%\` refers to the current working directory. In other systems change it accordingly or use absolute paths

7. Once the platform is running type `run_scenario` to start the scenario
8. Once the last event is finished, exit the platform using `exit`
9. From the host machine access the `FileOutput` folder and verify that there is an `output.txt` file
10. The file contains the events

See the running process:

![ecVCaWJ5Aw](https://user-images.githubusercontent.com/64461123/111652188-2c0b0380-8807-11eb-9287-575450a3cb03.gif)







