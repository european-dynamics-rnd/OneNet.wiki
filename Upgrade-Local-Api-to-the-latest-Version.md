## **OneNet Upgrade Guide on Users Premisses Server**

### 1. Stop your Onenet server

Go to to your Onenet installation on your local premises,
locate the folder where onenet docker-compose.yml file is and type the command ```docker-compose down``` to stop your server.

### 2. Restart the Server
Run the bellow commands to restart the server<br>
```
docker pull eurodynrnd/onenet-local-api:latest
docker pull eurodynrnd/onenet-ui:latest
docker-compose up --build -d
```