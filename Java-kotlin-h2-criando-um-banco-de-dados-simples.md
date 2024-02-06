Tenho um projeto em java/kotlin com spring, queria um banco de dados simples

SE POSSIVEL, não quero usar ferramentas com mysql, ou postgres
ChatGPT
Se você está procurando por um banco de dados simples e não quer utilizar MySQL ou PostgreSQL, uma opção leve e fácil de integrar com projetos Spring em Java/Kotlin é o H2 Database. O H2 é um banco de dados relacional escrito em Java e é muito popular para desenvolvimento local e testes devido à sua natureza incorporada.

Aqui estão os passos básicos para integrar o H2 Database em seu projeto Spring:

Adicione a dependência ao seu arquivo pom.xml (para Maven) ou build.gradle (para Gradle):

Para Maven:

xml
Copy code
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>1.4.200</version> <!-- Verifique a versão mais recente no repositório Maven -->
</dependency>
Para Gradle:

gradle
Copy code
implementation 'com.h2database:h2:1.4.200' // Verifique a versão mais recente no repositório Maven
Configure o banco de dados no arquivo application.properties ou application.yml:

properties
Copy code
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=password
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
Aqui, jdbc:h2:mem:testdb indica que estamos usando uma instância de banco de dados H2 em memória (para testes e desenvolvimento).

Acesse o console H2:

Por padrão, o console H2 fica disponível em http://localhost:8080/h2-console quando sua aplicação Spring estiver em execução. Certifique-se de que a configuração spring.h2.console.enabled=true esteja presente no seu arquivo de propriedades.

Acessando o Banco de Dados:

Use as credenciais definidas no arquivo de propriedades (usuário: sa, senha: password) para acessar o console H2 e interagir com o banco de dados.

Lembre-se de que o H2 é mais adequado para ambientes de desenvolvimento e testes, e para ambientes de produção, você pode considerar bancos de dados mais robustos como MySQL ou PostgreSQL.

User
conheço o h2, mas ele é memoria quero salvar os arquivos
ChatGPT
Se você deseja usar um banco de dados que persiste os dados em arquivos e não apenas em memória, você pode ajustar a configuração do H2 para usar um banco de dados em arquivo.

Aqui estão as etapas modificadas:

Adicione a dependência ao seu arquivo pom.xml (para Maven) ou build.gradle (para Gradle):

Maven:

xml
Copy code
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>1.4.200</version> <!-- Verifique a versão mais recente no repositório Maven -->
</dependency>
Gradle:

gradle
Copy code
implementation 'com.h2database:h2:1.4.200' // Verifique a versão mais recente no repositório Maven
Configure o banco de dados no arquivo application.properties ou application.yml:

properties
Copy code
spring.datasource.url=jdbc:h2:file:/path/to/your/db;DB_CLOSE_ON_EXIT=FALSE
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=password
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
Substitua /path/to/your/db pelo caminho desejado onde você deseja que o banco de dados H2 seja armazenado em arquivo. A opção DB_CLOSE_ON_EXIT=FALSE impede que o banco de dados seja fechado ao sair da aplicação.

Acesse o console H2 (opcional):

Se você deseja acessar o console H2, você ainda pode habilitá-lo da seguinte maneira:

properties
Copy code
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
Neste caso, o console H2 estará disponível em http://localhost:8080/h2-console quando a aplicação Spring estiver em execução.

Agora, os dados serão persistidos em arquivos no caminho especificado. Certifique-se de ajustar o caminho para um local apropriado em seu sistema de arquivos.