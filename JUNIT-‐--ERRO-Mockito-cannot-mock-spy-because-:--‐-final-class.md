
# Erro
```shell
org.mockito.exceptions.base.MockitoException: 
Cannot mock/spy class org.jasypt.encryption.pbe.StandardPBEStringEncryptor
Mockito cannot mock/spy because :
 - final class

	at org.springframework.boot.test.mock.mockito.MockitoTestExecutionListener.initMocks(MockitoTestExecutionListener.java:83)
	at org.springframework.boot.test.mock.mockito.MockitoTestExecutionListener.prepareTestInstance(MockitoTestExecutionListener.java:60)
	at org.springframework.test.context.TestContextManager.prepareTestInstance(TestContextManager.java:248)

```

# Diagnostico
ChatGPT
```java

```

***

# Tentativas
### Tentativa: mock-maker-inline
| Tentativa | Sucesso | Fracasso       | Repasse    |
| :---:   | :---: | :---: | :---: |
| 1 | 1   | 0   | 0   |


Adicione um arquivo
```shell
src/test/resources/mockito-extensions/org.mockito.plugins.MockMaker
```

com o conteudo
```java
mock-maker-inline
```
fonte: https://javadoc.io/static/org.mockito/mockito-core/5.6.0/org/mockito/Mockito.html#Mocking_Final

***

### Tentativa: trocar @RunWith port ExtendWith

| Tentativa | Sucesso | Fracasso       | Repasse    |
| :---:   | :---: | :---: | :---: |
| 1 | 1   | 0   | 0   |

Estava tratando um ojbeto enum (final) como uma classe

Erro 
```java
       // Configurando o comportamento do mock
        when(portalOrigin.getName()).thenReturn("Portal Name");

        // Definindo o portal na request
        request.setPortal(portalOrigin);
```

Solucao
```java
request.setPortal(PortalOrigin.VALOR1);
```

***

Repasse para 

