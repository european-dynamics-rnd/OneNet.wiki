You can access the `API Endpoints Swagger documentation` from onenet `onenet-local-api` Docker container on port `30001` using the address 
`http://<server address>:30001/api/swagger-ui/index.html?configUrl=/api/v3/api-docs/swagger-config#/`

or the `localhost` if you are accessing from the server where the docker containers are deployed
`http://localhost:30001/api/swagger-ui/index.html?configUrl=/api/v3/api-docs/swagger-config#/`

<img width="1136" alt="swagger" src="https://user-images.githubusercontent.com/47740658/199482719-bd869a19-2d14-4694-ba5c-8c887e9766bc.png">

## Execution Steps

### 1. Authenticate
The first endpoint to Use is the `/user/auth`. You can set your `Username` & `Password` to authenticate and receive a `jwt token` that will be used on the headers of all the other endpoints.

The username and password are the same that you use on the website `https://onenet-ngsi-ld.eurodyn.com`.

### 2. Consume Data
The first endpoint to Use is the `/user/auth`. You can set your `Username` & `Password` to authenticate and receive a `jwt token` that will be used on the headers of all the other endpoints.

The username and password are the same that you use on the website `https://onenet-ngsi-ld.eurodyn.com`.