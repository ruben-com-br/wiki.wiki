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
Step 4: obs erro
```bash
docker: Error response from daemon: Conflict. The container name "/sonar" is already in use by container "4abfb1ef18cf4ca4a7fb03457a07a6ee75b67a99b2f0e071a0244353668d19a6". You have to remove (or rename) that container to be able to reuse that name.
See 'docker run --help'.
```
solucao
```bash
docker stop sonar        # Para o container
docker rm sonar          # Remove o container
```



Step 5: Access the Sonar Dashboard

http://localhost:9000

ou

http://127.0.0.1:9000/


username: admin

password: admin

_Fonte:_
https://medium.com/@eloufirhatim/install-sonar-using-docker-b3a4592bc23b
