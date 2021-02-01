In order to be able to limit a node's CPU usage, there has to be software running in the node, that actually executes this limits. 

This is the task of the `src/main/bash/NodeLimit/limit.sh` script. It is a BASH script, made to run on shell based terminals that is to be deployed in the different nodes and communicates with the platform, receiving the limits send by it, and then applies them to the processes running on the machine it is deployed on.

# Communication with the platform

It works by consuming a REST resource produced by the edge diagnostics platform. It does that by sending a `GET` request to the defined URI and getting the resource as a response.

The REST resource contains information about three things:
- Node Tags: is the ID of the processes to limit in the machine (ideally any running instance of an application should have the edge node name as part of the command that was used to start it).
- Period and Quota: Within each given "period" (microseconds), a process is allowed to consume only up to
"quota" microseconds of CPU time. This is a way of effectively assigning a CPU percentage to a process or process group. 

# Cgroups

Once information on which processes to limit and by how much is obtained, the script uses Linux's [Cgroups](https://man7.org/linux/man-pages/man7/cgroups.7.html) to group and limit the actual resources for the processes. 

# Running the script

To deploy the script on a machine (node) :

1. Copy the file `src/main/bash/NodeLimit/limit.sh` into the target machine.

2. Locate in the directory where you copied the file

3. Set execution permission for the file using
    ```shell
    chmod +x limit.sh
    ```
4. Run the script:

    To do that the execution command is as follows:
    ```shell
    ./limit.sh [-v] -a $REQUEST_URL
    ```
    Where:
    - The `-v` flag is optional and activates verbose execution (Shows information about received data and steps of the process, mainly used for debugging).
    - The `-a` flag is necessary  and followed by `$REQUEST_URL` sets the address in which the GET requests will be send to (port is also to be specified). This is the address of the diagnostics platform with the defined URL added. The URL, is added when configuring the platform, specifically, a [REST Module](REST-Module). For a clearer explanation, see the provided [example](Running-Node-Resource-Limit)

    So, a normal execution of the script would be:
    ```shell
    ./limit.sh -a 39.103.192.7:30031/rest/limit
    ```



