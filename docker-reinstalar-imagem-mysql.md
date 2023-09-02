Listar Imagens Docker
```console
docker image list
```
Resultado
```console
REPOSITORY                         TAG              IMAGE ID       CREATED         SIZE
mysql                              latest           3842e9cdffd2   9 months ago    538MB
```
Remover mysql
```console
docker rmi 3842e9cdffd2
# em caso de erro use 
# docker rmi -f 3842e9cdffd2
```

Listar Imagens Docker
```console
docker image list
```

Baixe a imagem do docker MySQL no repositório online.
```console
docker pull mysql
```

Liste as imagens Docker instaladas em seu sistema.
```console
docker images
```

Aqui está a saída de comando:
```console
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
mysql               latest              e1d7dc9731da        7 days ago          544MB
```

Inicie um novo contêiner MySQL usando esta imagem Docker.
```console
docker run -d --name mysql-server -p 3306:3306 -e "MYSQL_ROOT_PASSWORD=rubencombr" mysql
```

Aqui está a saída de comando:
```console
e4a4aa78c2082dbc6e7d52953b8947aa2ac0f070d418f94d13ee8c24c26a95a3
```

Em nosso exemplo, a imagem Docker foi usada para iniciar um novo contêiner.

O novo contêiner está usando a porta local 3306.

O ID do contêiner é e4a4aa78c2dbc6e7d52953b8947a2ac0f070d418f94d13ee8c24c26a95a3.

A senha MySQL configurada foi rubencombr

Parabéns! Você terminou a instalação do MySQL Docker no Ubuntu Linux.