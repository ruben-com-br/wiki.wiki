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



Step 5: instalar front
```bash
npm install -g sonarqube-scanner
```
Step 5: Erro
```bash
 C:\Users\rborgesr\code\gat\git\GAT front 2\gat> npx sonarqube-scanner -D"sonar.projectKey=gat-front" -D"sonar.sources=." -D"sonar.host.url=http://127.0.0.1:9000" -D"sonar.token=sqp_eb79b5d6e615c0e7fcf0069643830324c6d7c65a"
[INFO]  Bootstrapper: Retrieving info from "package.json" file
[INFO]  Bootstrapper: Platform: win32 x64
[INFO]  Bootstrapper: Server URL: http://127.0.0.1:9000
[INFO]  Bootstrapper: Version: 4.2.7
[INFO]  Bootstrapper: SonarQube server version: 25.2.0
[INFO]  Bootstrapper: JRE provisioning is supported
[INFO]  Bootstrapper: Using JRE from the cache
node:events:496
      throw er; // Unhandled 'error' event
      ^

Error: spawn C:\Users\rborgesr\.sonar\cache\11a61a94d383e755b08b4e5890a13d148bc9f95b7149cbbeec62efb8c75a4a67\OpenJDK17U-jre_x64_windows_hotspot_17.0.13_11.zip_unzip\jdk-17.0.13+11-jre\bin\java.exe ENOENT
    at ChildProcess._handle.onexit (node:internal/child_process:285:19)
    at onErrorNT (node:internal/child_process:483:16)
    at process.processTicksAndRejections (node:internal/process/task_queues:90:21)
Emitted 'error' event on ChildProcess instance at:
    at ChildProcess._handle.onexit (node:internal/child_process:291:12)
    at onErrorNT (node:internal/child_process:483:16)
    at process.processTicksAndRejections (node:internal/process/task_queues:90:21) {
  errno: -4058,
  code: 'ENOENT',
penJDK17U-jre_x64_windows_hotspot_17.0.13_11.zip_unzip\\jdk-17.0.13+11-jre\\bin\\java.exe',
  spawnargs: [
    '-jar',
    'C:\\Users\\rborgesr\\.sonar\\cache\\3e45f3193f6c26be0f918a34012c4ae96b5d7d3b04499952bec9e0f0e695d0fb\\sonar-scanner-engine-shaded-25.2.0.102705-all.jar'
  ]
}

Node.js v22.11.0
```
Solucao
```
# instalar variavel de ambiente no powershell
$env:SONAR_SCANNER_OPTS="-Dsonar.java.jdkHome=C:\Program Files\AdoptOpenJDK\jdk-17.0.1.12-hotspot"
# limpar cache
C:\Users\rborgesr\.sonar\cache\
```
