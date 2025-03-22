# 📜 10 Mandamentos para Criação de Commits

Criar commits bem estruturados melhora a rastreabilidade, facilita revisões e mantém um histórico limpo do projeto. Aqui estão **10 mandamentos essenciais** para escrever commits eficazes:

## ✅ Os 10 Mandamentos Principais

| #  | Regra                                          | ✅ Bom Exemplo                                    | ❌ Ruim Exemplo                                  |
|----|-----------------------------------------------|--------------------------------------------------|------------------------------------------------|
| 1  | **Escreva mensagens claras e objetivas**     | `fix: corrige bug na validação de login`        | `Arrumei um bug`                               |
| 2  | **Use o padrão imperativo**                  | `add: implementa funcionalidade de exportação`  | `Adicionando funcionalidade de exportação`    |
| 3  | **Mantenha a primeira linha curta (< 72c)**  | `refactor: melhora estrutura do serviço X`      | `Refatoração do serviço X para melhorar a organização do código e facilitar a manutenção futura` |
| 4  | **Se necessário, adicione descrição detalhada** | `feat: adiciona suporte a múltiplos usuários`

  `
  - Implementa suporte a múltiplos usuários
  - Atualiza testes unitários
  - Melhora a estrutura do banco de dados
  ` | `Mudanças no sistema`                           |
| 5  | **Agrupe mudanças relacionadas**             | Um commit por funcionalidade                     | Vários arquivos alterados sem relação         |
| 6  | **Evite commits gigantes**                   | Pequenos commits frequentes                     | Um único commit para 500+ linhas de código    |
| 7  | **Não faça commits quebrados**               | O código deve sempre rodar corretamente         | Commits com código quebrado                   |
| 8  | **Siga convenções de mensagens**             | `fix:`, `feat:`, `refactor:`, `docs:`, etc.     | Mensagens sem padrão                          |
| 9  | **Evite mensagens genéricas**                | `fix: corrige erro na API de pedidos`           | `Correções feitas`                            |
| 10 | **Referencie issues ou tarefas quando possível** | `feat: adiciona upload de imagens (closes #32)` | `Fiz uma alteração`                           |

---

## 📜 20 Mandamentos Adicionais

Para um controle de versão mais eficiente, aqui estão **20 boas práticas extras**:

| #  | Regra                                          | ✅ Bom Exemplo                                    | ❌ Ruim Exemplo                                  |
|----|-----------------------------------------------|--------------------------------------------------|------------------------------------------------|
| 11 | **Evite commits desnecessários**             | Commits apenas para mudanças relevantes         | `Pequena alteração no README novamente`       |
| 12 | **Não commit mensagens sem sentido**         | `style: ajusta espaçamento no CSS`              | `asdfjkl;`                                     |
| 13 | **Não inclua arquivos temporários**          | Apenas código e arquivos essenciais             | `commitando node_modules`                      |
| 14 | **Use commits para documentar o progresso**  | Commits incrementais e explicativos             | Um único commit gigantesco para um projeto inteiro |
| 15 | **Prefira commits menores e frequentes**     | Atualizações pequenas e contínuas               | Deixar para commitar só no final              |
| 16 | **Não misture múltiplas alterações**         | Separar melhorias, correções e features         | Commit que adiciona feature e corrige bug junto |
| 17 | **Use commits atômicos**                     | Um commit = uma alteração lógica                | Um commit alterando múltiplas áreas diferentes |
| 18 | **Escreva commits pensando na equipe**       | Mensagens claras e úteis para outros devs       | Mensagens vagas e sem contexto                 |
| 19 | **Não suba código temporário ou de teste**   | `git add` apenas no que faz sentido             | `console.log('teste')` em produção             |
| 20 | **Se necessário, use rebase para organizar histórico** | `git rebase -i` para limpar commits desnecessários | Histórico bagunçado e cheio de "Correções" |
| 21 | **Evite commits com "WIP" (Work In Progress)** | `feat: adiciona tela de login funcional`        | `WIP: trabalhando na tela de login`           |
| 22 | **Não faça commits sem revisar o código**    | Testar antes de commitar                        | `commitando sem testar`                        |
| 23 | **Use `.gitignore` corretamente**            | Ignorar arquivos desnecessários                 | Adicionar arquivos de configuração local       |
| 24 | **Use `git commit --amend` para corrigir pequenos erros** | Ajustar o último commit antes de enviar         | Criar um novo commit só para corrigir um typo  |
| 25 | **Evite commits com comentários pessoais**   | `fix: corrige erro na validação`                | `Arrumei essa porcaria de bug`                 |
| 26 | **Evite commits de "merge" desnecessários** | `git pull --rebase` antes de subir código       | `Merge branch 'main'` a cada alteração         |
| 27 | **Se possível, escreva commits em inglês**   | `feat: add new payment method`                  | `Adicionado novo método de pagamento`          |
| 28 | **Faça squash em commits pequenos e redundantes** | `git rebase -i HEAD~4` para unir commits        | Vários commits pequenos como "Correção 1", "Correção 2" |
| 29 | **Use tags para marcar versões significativas** | `git tag -a v1.0.0 -m "Primeira versão"`        | Não usar tags                                  |
| 30 | **Seja consistente no estilo dos commits**   | Seguir um padrão como Conventional Commits      | Misturar estilos diferentes sem padrão         |

---

## 🎯 Conclusão

Seguir essas práticas torna o histórico do projeto **mais limpo, compreensível e profissional**. Bons commits ajudam toda a equipe a entender a evolução do código e facilitam a manutenção futura! 🚀
