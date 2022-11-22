## **OneNet Upgrade Guide on Users Premisses Server**

### 1. Stop your Onenet server

Go to to your Onenet installation on your local premises,
locate the folder where onenet docker-compose.yml file is and type the command ```docker-compose down``` to stop your server.

### 2. Download and replace the files

Clone the <https://github.com/european-dynamics-rnd/OneNet>  repository, by typing:
```
cd /opt/onenet-true-connector/
git clone https://github.com/european-dynamics-rnd/OneNet.git
```
and replace all the docker files with of your installation to the new ones that you just downloaded

### 3. Restart the Server
Run the bellow commands to restart the server<br>
```
docker pull eurodynrnd/onenet-local-api:latest
docker pull eurodynrnd/onenet-ui:latest
docker-compose up --build -d
```

## **OneNet Local Application Upgrade Guide**


On every client computer that you run Onenet you must also upgrade the Onenet Local Application by following the below steps:

1. Login to the Ui Application From https://onenet-ngsi-ld.eurodyn.com using the username & password that you received from the onenet administrator.

![](https://raw.githubusercontent.com/european-dynamics-rnd/OneNet/main/image3.png)

2. Download the Onenet Local Application installer from the "Useful documents" menu (*_Note new version available_*: Please assure that you have downloaded the newest version from the link)

![](https://raw.githubusercontent.com/european-dynamics-rnd/OneNet/main/usefuldocuments.jpg)

3. Double click & run the Application

![](https://raw.githubusercontent.com/european-dynamics-rnd/OneNet/main/onenetexe.jpg)

4. After running the web browser should popup and show the page below indicating that the application is running.

![onenet2](https://user-images.githubusercontent.com/69294371/203289055-6a667604-bb97-497e-a580-6e3587fbe534.png)
