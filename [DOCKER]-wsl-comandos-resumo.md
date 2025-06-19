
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

# docker comandos
```shell
# containers
sudo docker ps                            # ver containers em execucao
sudo docker ps -a                         # ver containers em execucao e os parados
sudo docker start nome_ou_id_container    # iniciar container
sudo docker stop nome_ou_id_container     # parar container
sudo docker rm nome_ou_id_container       # remover container

# postgres
docker pull postgres                      # baixar ultima versao estavel
docker pull postgres:9.6                  # baixar versao especifica

docker run --name meu_postgres -e POSTGRES_PASSWORD=adm -p 5432:5432 -d postgres # rodar container postgres fora do container (DBeaver, pgAdmin)
docker exec -it meu_postgres psql -U postgres # rodar container postgres dentro do container
docker start meu_postgres

# comandos postgre
CREATE DATABASE meu_banco;                # criar banco
\l                                        # listar bancos
\q                                        # sair

```