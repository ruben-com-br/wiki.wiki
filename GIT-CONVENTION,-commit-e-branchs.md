# Branchs
* feature/T-456-user-authentication
* bugfix/T-789-fix-header-styling
* hotfix/T-321-security-patch
> hotfix é bug em produção
* release/v2.0.1
* docs/T-654-update-readme


# Commit
### Types/Tipos:
```
build: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
build: Alterações que afetam o sistema de build ou dependências externas (exemplos de escopos: gulp, broccoli, npm)
Ex: build: update webpack to version 5
Ex: build: atualizar webpack para a versão 5

ci: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
ci: Alterações nos arquivos e scripts de configuração de CI (exemplos de escopos: Travis, Circle, BrowserStack, SauceLabs)
Ex: ci: add GitHub Actions workflow for testing
Ex: ci: adicionar workflow do GitHub Actions para testes

docs: Documentation only changes
docs: Alterações apenas na documentação
Ex: docs: update README with installation instructions
Ex: docs: atualizar README com instruções de instalação

feat: A new feature
feat: Uma nova funcionalidade
Ex: feat: add user authentication
Ex: feat: adicionar autenticação de usuário

fix: A bug fix
fix: Correção de um bug
Ex: fix: resolve issue with login button not working
Ex: fix: corrigir problema com o botão de login não funcionando

perf: A code change that improves performance
perf: Uma alteração no código que melhora o desempenho
Ex: perf: optimize database queries
Ex: perf: otimizar consultas ao banco de dados

refactor: A code change that neither fixes a bug nor adds a feature
refactor: Uma alteração no código que não corrige um bug nem adiciona uma funcionalidade
Ex: refactor: reorganize user service into smaller modules
Ex: refactor: reorganizar o serviço de usuário em módulos menores

style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
style: Alterações que não afetam o significado do código (espaçamento, formatação, falta de ponto e vírgula, etc)
Ex: style: fix indentation in main.js
Ex: style: corrigir indentação em main.js

test: Adding missing tests or correcting existing tests
test: Adicionar testes faltantes ou corrigir testes existentes
Ex: test: add unit tests for user validation
Ex: test: adicionar testes unitários para validação de usuário

chore: Changes that do not affect the production code or system logic, but are necessary for project maintenance
chore: Alterações que não afetam o código de produção ou a lógica do sistema, mas são necessárias para a manutenção do projeto
Ex: chore: update dependencies in package.json
Ex: chore: atualizar dependências no package.json
```

### Global/Local:

```
_tipo (local opcional) : mensagem_

feat(authentication): add user login functionality  
feat(autenticação): adicionar funcionalidade de login do usuário  

fix: resolve issue with broken search feature  
fix: corrigir problema com a funcionalidade de busca quebrada  
```