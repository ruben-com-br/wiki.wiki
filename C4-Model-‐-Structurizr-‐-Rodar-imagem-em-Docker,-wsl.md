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
Copiar exemplo para workspace.dsl
https://structurizr.com/dsl
```shell
workspace {

    model {
        user = person "User" "A user of my software system."
        softwareSystem = softwareSystem "Software System" "My software system."

        user -> softwareSystem "Uses"
    }

    views {
        systemContext softwareSystem "SystemContext" {
            include *
            autoLayout
        }

        styles {
            element "Software System" {
                background #1168bd
                color #ffffff
            }
            element "Person" {
                shape person
                background #08427b
                color #ffffff
            }
        }
    }
    
}
```

