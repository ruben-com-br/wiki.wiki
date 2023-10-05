
# Erro
```shell
org.junit.runners.model.InvalidTestClassError: Invalid test class 'com.viverebrasil.financeira.service.impl.InternetBankingServiceImplTest':
  1. No runnable methods

	at org.junit.runners.ParentRunner.validate(ParentRunner.java:525)
	at org.junit.runners.ParentRunner.<init>(ParentRunner.java:92)
	at org.junit.runners.BlockJUnit4ClassRunner.<init>(BlockJUnit4ClassRunner.java:74)
	at org.springframework.test.context.junit4.SpringJUnit4ClassRunner.<init>(SpringJUnit4ClassRunner.java:137)
	at org.springframework.test.context.junit4.SpringRunner.<init>(SpringRunner.java:49)
	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
	at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
	at org.junit.internal.builders.AnnotatedBuilder.buildRunner(AnnotatedBuilder.java:104)
```

# Diagnostico


```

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
