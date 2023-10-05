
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

```java
@RunWith(SpringRunner.class)
public class nomedaClasseTest {
```

# Tentativas [sucesso/tentativa]  repasse = 
### Tentativa: trocar @RunWith port ExtendWith [0/0] = 0%  repasse = 1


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

