
# Modes and Environment Variables - Modos e variáveis ​​de ambiente
## Modes
Modos padrão
```js
development MODO PADRÃO por vue-cli-service serve
test        MODO PADRÃO vue-cli-service test:unit
production  MODO PADRÃO vue-cli-service buildevue-cli-service test:e2e
```

Modos comando personaliado --mode

Sobressai ao modo padrão
```js
vue-cli-service build --mode development
```

## Variaveis Expostas


```js
VUE_APP -> Prefixo expoe a variavel (console.log)

FOO=bar                             # variavel não exposta
VUE_APP_NOT_SECRET_CODE=some_value  # variavel exposta

```





## Arquivos .env

```vue
.env                # Sempre Carregado
.env.local          # Local ignorado pelo GIT
.env.[mode]         # somente o modo
.env.[mode].local   # somente o modo carregado, Local ignorado pelo GIT


```
## Local Only Variables

```js
As informações confidenciais devm ser armazenados no arquivo.local
Exemplos: senhas
```
# imprimir variavel de ambiente
```js
console.log(process.env.VUE_APP_NOT_SECRET_CODE)
```

# Fonte
https://cli.vuejs.org/guide/mode-and-env.html#environment-variables