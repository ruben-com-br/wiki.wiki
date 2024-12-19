# Instalar WSL
https://github.com/ruben-com-br/wiki/wiki/Instalar-WSL

# instalar docker
https://github.com/ruben-com-br/wiki/wiki/Instalar-Docker-no-WSL

# instalar sonar qube
Step 1: Pull the Sonar Docker Image
```bash
docker pull sonarqube
```

Step 2: Create a Docker Network
```bash
docker network create sonar-network
```

Step 3: Start a Database Container
```bash
docker run -d --name sonar-db --network sonar-network -e POSTGRES_USER=sonar -e POSTGRES_PASSWORD=sonar -e POSTGRES_DB=sonar postgres:9.6
```

Step 4: Start the Sonar Container
```bash
docker run -d --name sonar -p 9000:9000 --network sonar-network -e SONARQUBE_JDBC_URL=jdbc:postgresql://sonar-db:5432/sonar -e SONAR_JDBC_USERNAME=sonar -e SONAR_JDBC_PASSWORD=sonar sonarqube
```

Step 5: Access the Sonar Dashboard

http://localhost:9000

ou

http://127.0.0.1:9000/


username: admin

password: admin

_Fonte:_
https://medium.com/@eloufirhatim/install-sonar-using-docker-b3a4592bc23b
