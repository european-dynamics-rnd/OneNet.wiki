1. Goto to your server,
locate the folder where onenet docker-compose.yml file is and type ```docker-compose down```

2. replace all the files with the new ones

3. Run commands <br>
```docker pull eurodynrnd/onenet-local-api:latest``` <br>
```docker pull eurodynrnd/onenet-ui:latest``` <br>
```docker-compose up --build -d```
