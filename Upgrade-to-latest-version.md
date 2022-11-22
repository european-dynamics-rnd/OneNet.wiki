Bellow are the steps to upgrade to the Last Version of Onenet

### 1. Stop your Onenet server

Goto to your Onenet installation on your local premises,
locate the folder where onenet docker-compose.yml file is and type the command ```docker-compose down``` to stop your server.

2. replace all the files with the new ones

3. Run commands <br>
```docker pull eurodynrnd/onenet-local-api:latest``` <br>
```docker pull eurodynrnd/onenet-ui:latest``` <br>
```docker-compose up --build -d```
