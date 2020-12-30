The REST API of the platform is entirely customizable, therefore, depending on the configuration of [`GenericGET`](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#generic-get) and [`GenericPOST`](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Input-Types#generic-post) IOs, the paths will be different. However, the required bodies for requests stay the same as specified in this page.

# Node Resource Control
  Fetch the resource used to [[limit|Limit-Script]] a node's CPU usage

## **URL**

  *To be configured in a [`GenericGET`](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#generic-get) definition*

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

 For a configuration with an input:
 ```json
 {"type":  "NodeResourceLimiter", "name": $NAME}
 ```
And outputs:
 ```json
 {"type": "GenericGET","name": $NAME, "address": "/limit","port": 4567},
 {"type":  "NodeResourceLimiter", "name": $NAME}
 ```
# Node Registration
  Register a node in the platform, based on the platforms [definition](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Basics#edge-node-1).

## **URL**

  *To be configured in a [`GenericPOST`](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Input-Types#generic-post) definition*

## **Method:**
  
   `POST`
  
## **Data**

  - `Content-Type`: `application/json`
  - Body: JSON object with the following fields:

      Field | Type | Example
      ---|---|---
      id | String |  `"node_1"`
      ipAddress | String  | `"172.10.0.111:10800"`
      connected | boolean  | `true`

## **Response:**

  - **200**: Success
  - **500**: Server Error, possible mistake in body

## **Sample Call:**

```bash
curl -X POST http://localhost:4567/node/register -H 'content-type: application/json' -d '{
  "id": "node1",
  "ipAddress": 172.10.0.111,
  "connected": true
}'
```
For a configuration with inputs:
 ```json
{"type": "MatchMaker-Random","name": $NAME},
{"type": "GenericPOST","name": $NAME,"address": "/node/register","port": 4567,
        "command" :  "register_node $body",
        "information": [],
        "@IOType" : "CustomCommand"
}
 ```
And outputs:
 ```json
{"type": "MatchMaker-Random","name": $NAME}
 ```

# Client Registration
Register a client in the platform , based on the platforms [definition](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Basics#edge-client-1).

## **URL**

  *To be configured in a [`GenericPOST`](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Input-Types#generic-post) definition*

## **Method:**
  
   `POST`
  
## **Data**

  - `Content-Type`: `application/json`
  - Body: JSON object with the following fields:

      Field | Type  | Example
      ---|---|---
      id | String |  `"client_1"`
        

## **Response:**

  - **200**: Success
  - **500**: Server Error, possible mistake in body

## **Sample Call:**

```bash
  curl -X POST http://localhost:4567/client/register -H 'content-type: application/json' -d '{
  "id" : "client1"
  }'
```
For a configuration with inputs:
 ```json
{"type": "MatchMaker-Random","name": $NAME},
{"type": "GenericPOST","name": $NAME,"address": "/client/register","port": 4567,
        "command" :  "register_client $body",
        "information": [],
        "@IOType" : "CustomCommand"
}
 ```
And outputs:
 ```json
{"type": "MatchMaker-Random","name": $NAME}
 ```
# Client Assignment

Perform match-making on a given client (should be registered first)

## **URL**

  *To be configured in a [`GenericPOST`](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Input-Types#generic-post) definition*


## **Method:**
  
  `POST`
  
## **Data**

  - `Content-Type`: `application/json`
  - Body: JSON object with the following fields:

      Field | Type  | Example
      ---|---|---
      id | String |  `"client_1"`

## **Response:**
  - **200**: Request send successfully (Not necessarily client assigned)

## **Sample Call:**

```bash
curl -X POST http://localhost:4567/client/assign -H 'content-type: application/json' -d '{
  "id" : "client1"
  }'
```

For a configuration with inputs:
 ```json
{"type": "MatchMaker-Random","name": $NAME},
{"type": "GenericPOST","name": $NAME,"address": "/client/assign","port": 4567,
        "command" :  "assign_client $id",
        "information": ["id"],
        "@IOType" : "CustomCommand"
      }
 ```
And outputs:
 ```json
{"type": "MatchMaker-Random","name": $NAME}
 ```


# Node Information Delivery
Fetch a resource containing connecting information about an assigned node for a given client
## **URL**

  *To be configured in a [`GenericGET`](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Output-Types#generic-get) definition*

## **Method:**

  `GET`
  
##  **URL Params**

   **Required:**
 
   `client_id=[String]` : ID of the client in which match-making was already performed (has an assigned node)

## **Response:**

- **200**: Success, the client had an assigned node
    - Content: JSON containing the node information (Same schema as [here](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/REST-API#node-registration))
- **404**: Not found, there is not a registered client with the given ID or it has not been assigned a node yet 
  

## **Sample Call:**
```bash
curl http://localhost:4567/client/get_node/client1
```

For a configuration with inputs:
 ```json
{"type": "MatchMaker-Random","name": $NAME},
And outputs:
 ```json
{"type": "GenericGET","name": $NAME, "address": "/client/get_node/:client_id","port": 4567}
 ```