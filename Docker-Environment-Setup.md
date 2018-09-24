## Prerequisites 
```console
# Install pre-reqs
sudo apt install git maven docker docker-compose default-jdk

# Clone the github repository
git clone https://github.com/OWASP/SecurityShepherd.git

# Change directory into the local copy of the repository
cd SecurityShepherd
```

## Docker (Ubuntu Linux Host)
```console
# Adds current user to the docker group (don't have to run docker with sudo)
sudo gpasswd -a $USER docker

# runs maven to generate the WAR and HTTPS Cert.
mvn -Pdocker clean install -DskipTests

# build the docker images, docker network and bring up the environment
docker-compose up
```

## Use the Application
When you see the following in the console output the application is ready to use!

```
secshep_tomcat | 24-Sep-2018 14:01:25.646 INFO [main] org.apache.catalina.startup.Catalina.start Server startup in 7987 ms
```

Open up an Internet Browser & type in the address bar;
```console
localhost
```

## Additional Notes
* To get your terminal back when running docker-compose (don't tail the logs) issue a -d ```docker-compose up -d```
* All environment variables can be configured in dotenv ```.env``` file in the root dir.


## Working with docker-compose

### Rebuild the WebApp
```console
mvn -Pdocker clean install -DskipTests

docker stop secshep_tomcat

docker rm secshep_tomcat

docker-compose build web

docker-compose up
```

### Rebuild everything
```console
mvn -Pdocker clean install -DskipTests

docker-compose build

docker-compose up
```

### Shutdown the environment
```console
docker-compose stop
```

### Start the environment 
```console
docker-compose start
```

### Wipe the environment (delete everything)
```console
docker-compose down
```