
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
A exceção que você está vendo, org.mockito.exceptions.base.MockitoException, ocorre quando o Mockito não consegue criar um mock ou um espião para uma classe específica, neste caso, a classe org.jasypt.encryption.pbe.StandardPBEStringEncryptor. Isso ocorre porque a classe StandardPBEStringEncryptor é final, ou seja, não pode ser estendida ou subclasse.

O Mockito não pode criar mocks de classes finais, porque ele cria subclasses dinamicamente para simular objetos, e classes finais não podem ser estendidas. Para resolver esse problema, você pode considerar outras abordagens:

Usar objetos reais: Se você estiver testando um componente que usa StandardPBEStringEncryptor, você pode usar uma instância real dessa classe em vez de criar um mock. Certifique-se de configurá-lo adequadamente para o seu cenário de teste.

Refatorar o código: Se possível, evite a dependência direta de classes finais em seu código. Pode ser necessário introduzir uma interface ou uma classe abstrata que possa ser usada para fins de teste.

Usar PowerMock: PowerMock é uma extensão do Mockito que permite trabalhar com classes finais, métodos estáticos e outras construções difíceis de serem testadas. No entanto, seu uso pode ser mais complexo e pode ter impacto na legibilidade do código de teste, portanto, use-o com cuidado.

Lembre-se de que a escolha da abordagem depende do seu cenário específico e das suas necessidades de teste. É importante manter um equilíbrio entre escrever testes eficazes e manter um código limpo e de fácil manutenção.
```

# Tentativas
### Tentativa: trocar @RunWith port ExtendWith

| Tentativa | Fracasso    | Sucesso    | Repasse    |
| :---:   | :---: | :---: | :---: |
| 1 | 0   | 0   | 1   |

Troque 
```java
@RunWith(SpringRunner.class)
public class ServiceImplTest {
```
Por
```java
@WebMvcTest(ServiceImpl.class)
@ContextConfiguration(classes=ServiceImpl.class)
@ExtendWith(SpringExtension.class)
```
Repasse para 

