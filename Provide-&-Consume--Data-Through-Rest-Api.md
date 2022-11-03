You can access the `API Endpoints Swagger documentation` from onenet `onenet-local-api` Docker container on port `30001` using the address 
`http://{server address}:30001/api/swagger-ui/index.html?configUrl=/api/v3/api-docs/swagger-config#/`

or the `localhost` if you are accessing from the server where the docker containers are deployed
`http://localhost:30001/api/swagger-ui/index.html?configUrl=/api/v3/api-docs/swagger-config#/`

<img width="1136" alt="swagger" src="https://user-images.githubusercontent.com/47740658/199482719-bd869a19-2d14-4694-ba5c-8c887e9766bc.png">

# Execution Steps

### 1. Authenticate
The first endpoint to Use is the `POST` `/user/auth`. On this endpoint you can set your `username` & `password` to authenticate and receive a `jwt token` that will be used on the headers of all the other endpoints.

The username and password are the same that you use on the website `https://onenet-ngsi-ld.eurodyn.com`.

<img width="471" alt="login" src="https://user-images.githubusercontent.com/47740658/199502404-a77daaaa-4494-4c2b-8db8-6270b5af90da.png">

### 2. Consume Data

#### 2.1 Get List of the data registries that you can Consume
Using the `GET` `/consume-data/page/{page}` endpoint you can get a list of the registries of the available data to be consumed by the user that was authenticated.

It is an endpoint similar to the Consume Data functionality on the Ui. 

![consume_data](https://user-images.githubusercontent.com/47740658/199504224-9ef816f6-9761-416c-b55e-1b9031a6bc71.png)

#### 2.2 Download the file by a registry id

Using the `GET` `/consume-data/by-id?id={id}` endpoint you can get the actual file data by a registry id that was on the 2.1 registrie's list.

### 3. Provide Data

#### 3.1 Get List of the data registries that you have provided
Using the `GET` `/provide-data/page/{page}` endpoint you can get a list of the registries of the available data that you have already provided.

It is an endpoint similar to the Provide Data functionality on the Ui. 

![provide_data_2](https://user-images.githubusercontent.com/47740658/199513866-b544db80-4a21-41b4-9645-28db3edc03d0.png)

#### 3.2 Provide a File to Other Users

Using the `POST` `/provide-data/` endpoint you can upload a file and proivde it to other users.
The Json body of that endpoint is as follows

```
{
    "code": "registry entry code"
    "title": "registry entry title",
    "description": "registry entry description",
    "filename": "ex. weather_data.xml",
    "file": " file data in base 64 format",
    "data_offering_id": "eada8855-cc36-4b2e-acf2-e5200a6069ae",
}
```

On the `file` field you must write the actual file to be provided. It must be a base64 string containing the contents of the file.
 
The `data_offering_id` is the field that defines who is going to receive this file. It must be an id of your Offered Services. The users that are registered to that Offered Service id are going to receive this file.


### 4. Your Offered Services

Using the `GET` `offered-services/page/{page}` endpoint you can get a list of the registries of your Offered Services.

It is an endpoint similar to the `My Offered Services` functionality on the Ui. 

![offered_services_2](https://user-images.githubusercontent.com/47740658/199510852-2be0edd8-fdf9-4308-baac-4f77ad95ee06.png)
