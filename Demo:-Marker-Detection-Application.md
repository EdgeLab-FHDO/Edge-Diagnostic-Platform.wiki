We've included a sample demo application where we deploy an Edge Marker Detection Application to AdvantEdge.

# 1. Setup AdvantEdge environment with multiple Client and Server instances.

## Steps

1. Make sure AdvantEDGE can be ran on your Virtual Machine. To deploy AdvantEDGE in your machine (or any other) follow the instructions [here](https://github.com/InterDigitalInc/AdvantEDGE/wiki/deploy-advantedge).
2. Dockerize the sample Client and Server application
    - Download and copy the project source files to your Virtual Machine
    - Move the Dockerfile of the application you're building from `src/main/resources/<application_name>` to `src/main/`
    - Run `docker build --tag meep-docker-registry:30001/<application_name>` and `docker push meep-docker-registry:30001/<application_name>`
3. Run AdvantEDGE create a new Scenario and import `marker-detection-test.yaml`
4. Create new Sandbox and run the previously created Scenario in the newly created sandbox

## Deployment Requirement
### Deploying Your Own Application

When deploying your own application, make sure to pay attention to these:

    - The `Dockerfile` must be for building only, as execution would be done by AdvantEDGE

### Modifying The AdvantEdge Deployment

When deploying multiple instances of the Client and Servers, there are some changes that must be done to the deployed application in AdvantEDGE. The following changes can be made from AdvantEDGE's Configure page or by modifying the `marker-detection-test.yaml`

    - Setup in AdvantEDGE:
Value | Description | Example
---|---|---
image | The complete image name for your application, including the meep-docker-registry | 'meep-docker-registry:30001/<application_name>'
command | The main command, most of the time it is `/bin/bash` | /bin/bash
arguments | The command that would be run as an argument to the commands, this includes your main application | -c, export; ./<run_script>.sh;

For the Edge Application, there are some extra parameters that you need to change:
Value | Description | Example
---|---|---
port | The port exposed by the Edge Application node | 10300
protocol | The protocol allowed on the exposed port | TCP

    - Running the sample Client application
      the run script for Client is `client_exe.sh`and it has the following parameters:

Parameter | Argument | Description | Example
---|---|--- |--
Client ID | -i | The identification name that would be registered to the Master | client13 
MasterURL | -m | URL of the Master | https://localhost:4567
Beat Command | -b  | REST End Point for the Client registry in the Master | /client/register
Get Server Command | -s  | REST End Point for getting the Server from Master | /client/get_node

    - Running the sample Server application
      the run script for Server is `server_exe.sh`and it has the following parameters:
-i 13 -a edge-app -m https://localhost -b /node -p 10300
Parameter | Argument | Description | Example
---|---|---|---
Server ID | -i | The identification name that would be registered to the Master | server13 
Server IP | -a | Address for that would be given to the Client by Master to establish TCP Connection | edge-app
Port | -p  | Port that would be given to the Client by Master to establish TCP Connection, this must correspond to the port exposed in `Setup in AdvantEDGE` | 10300
MasterURL | -m | URL of the Master | https://localhost:4567
Beat Command | -b  | REST End Point for the Server registry in the Master | /node/register
Connected | -c  | OPTIONAL connected value of the Server | true