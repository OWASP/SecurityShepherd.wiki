## Prerequisites 
* Git
* Maven
* Docker
* Docker-Compose
* JDK

### Install
```sudo apt install git maven docker docker-compose default-jdk```

### Clone the repo
```git clone https://github.com/OWASP/SecurityShepherd.git```

```cd``` into the directory where you cloned the repo

## Docker (Linux Host)
1. Firstly run maven (```mvn```) to generate the WAR and HTTPS Cert. 
2. Then run ```docker-compose``` to bring up the environment. 
3. Open a browser and type ```localhost``` in the address bar from the host machine running docker. To hit Security Shepherd from a remote machine use the IP or hostname of the host machine.

* ```mvn -Pdocker clean install -DskipTests```
* ```docker-compose up```

To get your terminal back (don't tail the logs) issue a -d ```docker-compose up -d```

Note: All environment variables can be configured in dotenv ```.env``` file in the root dir.

### Working with docker-compose
To rebuild everything again
* ```mvn -Pdocker clean install -DskipTests```
* ```docker-compose build```
* ```docker-compose up```
 
To rebuild only docker
* ```docker-compose build```
* ```docker-compose up```

To shutdown the environment
* ```docker-compose stop```

To start the environment 
* ```docker-compose start```

To wipe the environment (delete everything)
* ```docker-compose down```