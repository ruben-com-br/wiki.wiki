# 1 Crie uma pasta aonde vai ser armazenada o dsl

# 2. Baixe a imagem
```shell
docker pull structurizr/lite
docker run -it --rm -p 8080:8080 -v PATH:/usr/local/structurizr structurizr/lite
```
Rodar 
```shell
docker pull structurizr/lite
docker run -it --rm -p 8080:8080 -v /home/ruben/:/usr/local/structurizr structurizr/lite
```
