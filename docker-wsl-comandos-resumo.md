
# instalar docker
Tutorial - instalar wsl

https://github.com/codeedu/wsl2-docker-quickstart#docker-engine-docker-nativo-diretamente-instalado-no-wsl2
# iniciar/status docker

```shell
sudo service docker status
sudo service docker start
```

# montar / levantar docker
```shell
sudo docker-compose build
sudo docker-compose up
```
* obs: na primeira vez pode usar o up, 
mas sempre que tiver uma alteração use o build, e depois o up