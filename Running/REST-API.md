# Command Execution
  Execute a command in the platform. 

## **URL**

  `/node/execute/:command`

## **Method:**
  
   `POST`

##  **URL Params**

   **Required:**
 
   `command=[String]`: Command to be executed (RestInput will generate this as reading)

## **Data**

    *None*

## **Response:**

    - **200**: Success

## **Sample Call:**

 ```
 curl http://localhost:4567/node/execute/exit 
 ```
# Node Resource Control
  Fetch the resource used to [[limit|Limit-Script]] a node's CPU usage

## **URL**

  `/limit`

## **Method:**
  
   `GET`

## **Response:**

    - **200**: Success
        - **Content**:
            If a limit was defined:
            ```json
            {
                "$NODE_TAG": "$QUOTA_US_$PERIOD_US"
            }
            ```
            Otherwise
            ```json
            {}
            ```

## **Sample Call:**

 ```
 curl http://localhost:4567/limit 
 ```
# Node Registration
  Register a node in the platform.

## **URL**

  `/node/register`

## **Method:**
  
   `POST`
  
## **Data**

    - `Content-Type`: `application/json`
    - Body: JSON object with the following fields:

        Field | Type | Description | Example
        ---|---|---|---
        id | String | Unique identifier of the node | `"node_1"`
        ipAddress | String | IP address of the node | `"172.10.0.111"`
        port | int | Port on which the server is located | `10800`
        connected | boolean | Whether the node is still online or not | `true`

## **Response:**

    - **200**: Success
    - **500**: Server Error, possible mistake in body

## **Sample Call:**

 ```bash
 curl -X POST http://localhost:4567/node/register -H 'content-type: application/json' -d '{
    "id": "node1",
    "ipAddress": 172.10.0.111,
    "port" : 10800
    "connected": true
}'
 ```
# Client Registration
Register a client in the platform.

## **URL**

  `/client/register`

## **Method:**
  
   `POST`
  
## **Data**

    - `Content-Type`: `application/json`
    - Body: JSON object with the following fields:

        Field | Type | Description | Example
        ---|---|---|---
        id | String | Unique identifier of the client | `"client_1"`
        

## **Response:**

    - **200**: Success
    - **500**: Server Error, possible mistake in body

## **Sample Call:**

 ```bash
curl -X POST http://localhost:4567/client/register -H 'content-type: application/json' -d '{
	"id" : "client1"
}'
 ```
# Client Assignment

Perform match-making on a given client (should be registered first)

## **URL**

    `/client/assign/:client_id`

## **Method:**
  
  `POST`
  
##  **URL Params**

   **Required:**
 
   `client_id=[String]` : ID of the registered client to perform match-making on


## **Data**

  *None*

## **Response:**
  - **200**: Request send successfully (Not necessarily client assigned)

## **Sample Call:**

  ```bash
  curl -X POST http://localhost:4567/client/assign/client1
  ```
# Node Information Delivery
Fetch a resource containing connecting information about an assigned node for a given client
## **URL**

  `/client/get_node/:client_id`

## **Method:**

  `GET`
  
##  **URL Params**

   **Required:**
 
   `client_id=[String]` : ID of the client in which match-making was already performed (has an assigned node)

## **Response:**

- **200**: Success, the client had an assigned node
    - Content: JSON containing the node information (Same schema as [here]())
- **404**: Not found, there is not a registered client with the given ID or it has not been assigned a node yet 
  

## **Sample Call:**
```bash
curl http://localhost:4567/client/get_node/client1
```