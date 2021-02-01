The platform is able tom interact with remote terminals, by executing commands and also being able to send files over [SCP](https://en.wikipedia.org/wiki/Secure_copy_protocol).

In order to do so, a [Remote Execution Module](Remote-Execution-Module) is used. Below, step-by-step instructions as well as an example are provided

# Running Steps

1. For the machine that the platform will connect to, is necessary to have OpenSSH package installed. This is standard in almost all linux distributions. Once that is verified, the following information about the machine is needed:
   - Username
   - Password (Used for executing commands as root (sudo))
   - IP address (using the `ifconfig` command)
   - SSH Port (Normally 22)

2. Configure the platform to use SSH remote execution. For this, the configuration file needs to be defined in the following way (This can be the `src/main/resources/Configuration.json` file or any other):

    - The required modules are: 
        - A `ConsoleModule` for interacting with the platform
        - A `RemoteExecutionModule` for using the SSH Client.
        - A `UtilityModule` for being able to exit the execution.

    - The connections required are:
        - Between the `.in` of the Console Module and `.control` of the Utility Module to exit.
        - Between the `.in` of the Console Module and `.ssh.out` of the Remote Execution Module to setup the SSH connection as well as sending the commands and files.
3. Run the platform
4. Type the defined command to set up the SSH Connection
5. Type the commands to execute remote commands or send files
6. Once the SHH session is established, commands will be executed in the target machine, and files can be sent directly.

# Example

## Requirements
We will use a linux virtual machine to act as remote machine. In our case, we mounted an Ubuntu 19.10 image using [Virtual Box](https://www.virtualbox.org/). Is important to verify that OpenSSH package is installed.

## Steps

1. First of all, we will create a file to send and execute in the remote machine. For this, in `src/test/resources/ManualTestResources/SSHClientTest/dummy.sh` we will create a simple BASH script:
   
    ```bash
    #!/usr/bin/env bash
    while :
    do
    echo "Doing something"
    sleep 2
    done
    ```

2. Then, we start the VM and login into the system. We make sure, the VM is accessible from outside and grab the following data:
   - Username
   - Password
   - VM's IP address (using the `ifconfig` command)
   - SSH Port (Normally 22)

3. We then create in `src/test/resources/Modules/RemoteExecution/SSHClient/SSHClientConfiguration.json` a configuration file for the platform. According to what is shown above, this file will look like this:

    ```json
    {
    "modules": [
        {"type": "ConsoleModule", "name": "console"},
        {"type": "UtilityModule", "name": "util"},
        {"type" : "RemoteExecutionModule", "name": "remote"}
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
        "out" : "remote.ssh.out",
        "commands" : {
            "test_setup" : "ssh setup <$IP> <$PORT> <$USERNAME> <$PASSWORD>",
            "send_dummy" : "ssh sendFile src/test/resources/ManualTestResources/SSHClientTest/dummy.sh /home/<$USERNAME>/dummy.sh",
            "see_files" : "ssh execute -f ls",
            "execute_dummy" : "ssh execute -b bash dummy.sh",
            "execute_dummy_sudo" : "ssh execute -b sudo bash dummy.sh",
            "check_processes" : "ssh execute -f ps -ef | grep dummy | grep -v grep",
            "kill $PID" : "ssh execute -f sudo kill $PID"
        }
        }
    ]
    }
    ```
    >In lines 16 and 17:
    >```
    >"test_setup" : "ssh setup <$IP> <$PORT> <$USERNAME> <$PASSWORD>",
    >"send_dummy" : "ssh sendFile src/test/resources/ManualTestResources/SSHClientTest/dummy.sh /home/<$USERNAME>/dummy.sh" 
    >```
    >Replace the placeholders (<$>) with your own values
4. Run the master
5. Type `test_setup` to set up the client
6. Type `see_files` to verify the dummy file is not on the VM
7. Type `send_dummy` to send the `dummy.sh` file
8.  Type `see_files` again, to verify the file is now in the VM.
9.  Type `execute_dummy` to start the bash script in the VM
10. Type `check_processes` to see that there is a process running for dummy.sh
11. Type `execute_dummy_sudo` to start the bash script as root in the VM
12. Type `check_processes` to see that there is another process running for dummy.sh
13. Check the processes PID and type `kill $PID` with each one of them
14. Type `check_processes` one last time to verify there is no more dummy processes
15. Type `exit`


![ssh_test](https://user-images.githubusercontent.com/64461123/100517558-98e08c00-318b-11eb-88e4-1503d53a98dd.gif)