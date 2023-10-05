
# Erro
```shell
java.lang.IllegalStateException: Failed to load ApplicationContext

	at org.springframework.test.context.cache.DefaultCacheAwareContextLoaderDelegate.loadContext(DefaultCacheAwareContextLoaderDelegate.java:98)
	at org.springframework.test.context.support.DefaultTestContext.getApplicationContext(DefaultTestContext.java:124)
	at org.springframework.test.context.support.DependencyInjectionTestExecutionListener.injectDependencies(DependencyInjectionTestExecutionListener.java:118)
	at org.springframework.test.context.support.DependencyInjectionTestExecutionListener.prepareTestInstance(DependencyInjectionTestExecutionListener.java:83)
	at org.springframework.boot.test.autoconfigure.SpringBootDependencyInjectionTestExecutionListener.prepareTestInstance
```
Resumindo o java encontrou 2 classes princiapis

# Diagnostico

CHATGPT
```
O erro "java.lang.IllegalStateException: Failed to load ApplicationContext" ocorre quando o Spring não consegue carregar o contexto de aplicação durante a execução de um teste. Isso pode acontecer por várias razões. Vamos examinar seu código de teste e ver se podemos identificar o problema.
```

# Tentativas [Tentativa/sucesso]
### Tentativa: trocar @RunWith port ExtendWith [1/1] = 100%

Troque 
```java
@RunWith(SpringRunner.class)
```
Por
```java
@ExtendWith(SpringExtension.class)
```
