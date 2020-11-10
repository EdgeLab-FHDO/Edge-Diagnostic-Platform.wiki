Match-making and in a more general way (edge) resource allocation is one of the platform's main functionalities. Summarized, its the task of assigning the "best" node to a certain application based on different criteria (can include performance, resources available, latency, etc.)

To understand the theoretical background behind the Match-Making process, refer to the [[Basics]] section. 

The different types of Match-making algorithms as well as instructions on how to perform match-making on the platform and an example are shown below.

# Match-Making algorithms

The platform supports the following Match-making algorithms:
- Random: Select a random node from the available ones. To define it in the configuration file:

    ```json
    {"type": "MatchMaker-Random","name": $NAME}
    ```

# Running Steps
1. Define the configuration of the platform in the `/src/main/resources/Configuration.json` file:

    - For Match-making Its required to have the following I/O definitions:
        - Input of type `ConsoleInput` called `console_in` 
        - `RestInput` input for handling client and node registrations as well as assignment requests, as well as defining the port for the REST server.
        - `MatchMaker` input and output with the same name (same instance). It can be of any of the supported types (see above).
        - `RestOutput` output
        - `MasterUtility` output, to be able to exit the app and run the REST server and the input threads.

    - The connections needed are:
        - Between the `ConsoleInput` and the `MasterUtility` to start the different threads needed (REST server, `RestInput` and `MatchMaker`)
        - Between the `RestInput` and the `MatchMaker` instance to handle all requests
        - Between the `MatchMaker` and the `RestOutput` to be able to deliver the connection information to the client.
2. Run the application
3. Start the REST server
4. Start the threads for the `RestInput` and `MatchMaker` inputs
5. Register the node via a POST request (Check the REST API [[specification|REST-API]]).
6. Register the client via a POST request (Check the REST API [[specification|REST-API]])
7. Send an assignment request from the client (Check the REST API [[specification|REST-API]])
8. Fetch the connection information from the client with a GET request (Check the REST API [[specification|REST-API]])

# Example

