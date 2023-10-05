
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

```java
@RunWith(SpringRunner.class)
public class nomedaClasseTest {
```

# Tentativas [sucesso/tentativa]  repasse = 
### Tentativa: trocar @RunWith port ExtendWith [0/0] = 0%  repasse = 1

| Tentativa | Fracasso    | Sucesso    | Repasse    |
| :---:   | :---: | :---: | :---: |
| 1 | 0   | 0   | 1   |


Troque 
```java
@RunWith(SpringRunner.class)
public class nomedaClasseTest {
```
Por
```java
@WebMvcTest(ServiceImpl.class)
@ContextConfiguration(classes=ServiceImpl.class)
@ExtendWith(SpringExtension.class)
```
Repasse para 

https://github.com/rubengyn/wiki/wiki/JUNIT-%E2%80%90--ERRO-org.mockito.exceptions.base.MockitoException:--Cannot-mock-spy-class-org.jasypt.encryption.pbe.StandardPBEStringEncryptor-Mockito-cannot-mock-spy-because-:
