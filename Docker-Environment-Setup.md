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

### Initial Setup
```console
# Add current user to the docker group (don't have to run docker with sudo)
sudo gpasswd -a $USER docker

# Run maven to generate the WAR and HTTPS Cert.
mvn -Pdocker clean install -DskipTests

# Build the docker images, docker network and bring up the environment
docker-compose up
```

### Update the web application

```console
# When you have code changes you can view them by updating the web app
mvn -Pdocker clean install -DskipTests

docker rm -f secshep_tomcat

docker-compose build web

docker-compose up -d
```

## Use the Application
Open up an Internet Browser & type in the address bar;

* [localhost](http://localhost)
 
To login use the following credentials (you will be asked to update after login);
* username: ```admin```
* password: ```password```


## Additional Notes
* To get your terminal back when running docker-compose (don't tail the logs) issue a -d 
```console 
docker-compose up -d
```
* All environment variables can be configured in dotenv ```.env``` file in the root dir.

## Security Shepherd through ```docker-compose```

### Shutdown Containers
```console
# The web app
docker-compose stop web

# The db
docker-compose stop db

# Everything
docker-compose stop
```

### Start Containers
```console
# The web app
docker-compose start web

# The db
docker-compose start db

# Everything
docker-compose start
```

### Rebuild Web App
```console
# When you have code changes you can view them by updating the web app
mvn -Pdocker clean install -DskipTests

docker rm -f secshep_tomcat

docker-compose build web

docker-compose up -d
```

### Rebuild everything
```console
# Build the WAR & generate the TLS cert
mvn -Pdocker clean install -DskipTests

# WARNING - All data will be lost from the database
# remove all docker containers
docker-compose down

# build the environment
docker-compose build

# bring the environment up
docker-compose up
```

### Remove the Containers
```console
# Remove the web container
docker rm -f secshep_tomcat

# WARNING - All data will be lost from the database
# Remove the database container
docker rm -f secshep_mysql

# WARNING - All data will be lost from the database
# Remove all containers
docker-compose down
```

### Wipe everything
```console
# WARNING - All data will be lost from database
# All Security Shepherd images will be wiped
docker-compose down --rmi all
```