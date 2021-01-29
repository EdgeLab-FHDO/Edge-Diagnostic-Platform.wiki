# REST Module Example

This example shows how to correctly use the [REST Module](REST-Module) and its customizable inputs and outputs.

1. We will need to [configure](../Using-the-platform) the platform. For this, in this case we will define a file at `src/test/resources/Modules/REST/RESTTestConfiguration.json`, with the following content:
   
```json
{
  "modules": [
    {"type": "ConsoleModule", "name": "console"},
    {"type": "UtilityModule", "name": "util"},
    {
      "type" : "RESTModule",
      "name":  "rest",
      "port": 4567,
      "baseURL": "/rest",
      "POST" : [
        {"name" : "post1","URL": "/post_test","command": "test $body","information":  []},
        {"name" : "post2","URL": "/post_test2","command": "test2 $name $number","information": ["name", "number"]}
      ],
      "GET" : [
        {"name" : "get1", "URL":  "/get_test"},
        {"name": "get2", "URL": "/get_test2/:id"}
      ]
    }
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
      "in" : "rest.post1",
      "out" : "console.out",
      "commands" : {
        "test $body" : "console $body"
      }
    },
    {
      "in" : "rest.post2",
      "out" : "console.out",
      "commands" : {
        "test2 $name $number" : "console $name $number"
      }
    },
    {
      "in" : "console.in",
      "out" : "rest.get1",
      "commands" : {
        "get_test": "toGET resource {\"name\": \"example\",\"number\": 874}"
      }
    },
    {
      "in" : "console.in",
      "out" : "rest.get2",
      "commands" : {
        "get_test2": "toGET resource id1 {\"name\": \"example2\",\"number\": 169}"
      }
    }
  ]
}
```
Note that:
- Three modules are used: A `ConsoleModule` to enter the different commands, a `UtilityModule` to be able to exit at the end and a `RESTModule` to showcase its functionalities.
- The `RESTModule` is configured to be exposed on port `4567`, with a base URL of `"/rest"`
- Two `POSTInput` instances are added to the `RESTModule`. Both on different URLs and showing the [two possible ways](Configuring-REST-Input) of configuring an input of this type.
- Two `GETOutput` instances are also added to the module. Both in different URLs and one with a path parameter (`:id`)
- In the connections, referring to the different inputs and outputs of the REST Module, is done with the module name and the io name. For example `rest.post1`
- For the POST inputs, the same command set in their definition is used when creating connections
- The platform will be configured in a way that:
  - A `POST` request to `http://localhost:4567/rest/post_test`, will result in the body of the request printed on console
  - A POST request to `http://localhost:4567/rest/post_test2`, will have to include the parameters `name` and `number` in the request, and these will be printed to the console
  - A `GET` request to `http://localhost:4567/rest/get_test` made after typing the command get_test, will fetch a REST resource with the body `{\"name\": \"example\",\"number\": 874}"`
  - A `GET` request to `http://localhost:4567/rest/get_test2/id1` made after typing `get_test2`, will result in a response with the body `{\"name\": \"example2\",\"number\": 169}`


2. Once configured we can [run](https://github.com/EdgeLab-FHDO/Edge-Diagnostic-Platform/wiki/Using-the-platform#running-the-app) the platform using the custom configuration path command (and *autostart* enabled).

```bat
.\gradlew --console=plain run --args="-c src/test/resources/Modules/REST/RESTTestConfiguration.json"
```

### **Testing the inputs**

The platform will start running, and the rest server will be online. First, in other terminal we will do a POST request (In this case using cURL but any other way of doing it also works):
```sh
curl --request POST 'localhost:4567/rest/post_test1' --header 'Content-Type: application/json' --data-raw '{ "name" : "exampleName", "number": 157 }'
```
>For the requests, we will assume that the platform and the requests tool are in the same computer, in other words, we will make our request to `http://localhost`. If the platform is deployed else where, its IP address should be used.


Back to the platform, we see that the following was printed to the console
```
{\"name\": \"exampleName\",\"number\": 157}
```

Making the same request to the other `POSTInput`:
```sh
curl --request POST 'localhost:4567/rest/post_test2' --header 'Content-Type: application/json' --data-raw '{ "name" : "exampleName", "number": 157 }'
```
Makes the platform output the following to the console:
```
exampleName 157
```

### **Testing the outputs**

Now, to test the GET outputs, first, let's type the following in the platform's console:
```
get_test
```

Then, making a GET request to the first output:
```sh
curl --request GET 'localhost:4567/rest/get_test'
```
Returns
```
{"name": "example","number": 874}
```

Finally, after typing in the platform
```
get_test2
```

Making a GET request with a parameter `id1`:
```sh
curl --request GET 'localhost:4567/rest/get_test2/id1'
```
Gets us the expected response
```
{\"name\": \"example2\",\n\"number\": 169}"
```