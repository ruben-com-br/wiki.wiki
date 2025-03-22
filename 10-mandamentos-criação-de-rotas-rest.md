# 10 Mandamentos da Criação de Rotas REST

Ao criar uma API REST, seguir boas práticas ajuda a manter a organização, previsibilidade e usabilidade. Aqui estão os **10 mandamentos** essenciais para o design de rotas RESTful:

## 📜 Os 10 Mandamentos Principais

| #  | Regra                                              | ✅ Bom Exemplo                                    | ❌ Ruim Exemplo                                  |
|----|---------------------------------------------------|--------------------------------------------------|------------------------------------------------|
| 1  | **Use substantivos, não verbos**                 | `GET /users`                                    | `GET /getUsers`                                |
| 2  | **Utilize padrões HTTP corretamente**            | `POST /orders` (Criar um pedido)                | `GET /createOrder`                             |
| 3  | **Evite verbos no nome da rota**                 | `DELETE /products/123`                          | `POST /deleteProduct?id=123`                   |
| 4  | **Use plural para coleções**                     | `GET /customers`                                | `GET /customer-list`                           |
| 5  | **Identificadores na URL, não no query param**   | `GET /users/45`                                 | `GET /users?id=45`                             |
| 6  | **Mantenha a hierarquia lógica**                 | `GET /users/12/orders`                          | `GET /getUserOrders?userId=12`                 |
| 7  | **Use status codes corretamente**                | `201 Created` após `POST /orders`               | `200 OK` para criação                          |
| 8  | **Evite colocar "api" na URL**                   | `GET /products`                                 | `GET /api/v1/products`                         |
| 9  | **Prefira snake_case ou kebab-case**             | `GET /user-profiles`                            | `GET /userProfiles`                            |
| 10 | **Evite expor detalhes técnicos desnecessários** | `GET /orders/123`                               | `GET /orders?id=123&useCache=false&verbose=1` |

---

## 📜 10 Mandamentos Adicionais

Além dos princípios fundamentais, aqui estão mais **10 boas práticas** para aprimorar suas rotas REST:

| #  | Regra                                              | ✅ Bom Exemplo                                    | ❌ Ruim Exemplo                                  |
|----|---------------------------------------------------|--------------------------------------------------|------------------------------------------------|
| 11 | **Evite endpoints genéricos como `/doAction`**   | `POST /orders/123/cancel`                       | `POST /doAction?action=cancelOrder&id=123`   |
| 12 | **Use versionamento corretamente**               | `GET /v1/users`                                 | `GET /users?version=1`                       |
| 13 | **Não use extensões na URL**                     | `GET /users/45`                                 | `GET /users/45.json`                         |
| 14 | **Evite retornar códigos de erro genéricos**     | `404 Not Found` para recurso inexistente       | `200 OK` com mensagem `"Erro: não encontrado"` |
| 15 | **Padronize a nomenclatura das rotas**           | `GET /products` e `GET /orders`                 | `GET /listProducts` e `GET /fetchOrders`     |
| 16 | **Use filtros via query params corretamente**    | `GET /products?category=electronics&sort=price` | `GET /products/electronics/price/asc`        |
| 17 | **Evite respostas excessivamente verbosas**      | `GET /users/12` retorna apenas dados essenciais | `GET /users/12` retorna metadados irrelevantes |
| 18 | **Forneça suporte para paginação**              | `GET /products?page=2&size=10`                  | `GET /products` retornando 10.000 itens      |
| 19 | **Permita expandir detalhes opcionais**         | `GET /orders/123?include=items,customer`       | `GET /orders/123/full`                       |
| 20 | **Evite endpoints inseguros**                    | `PATCH /users/123/password` com autenticação   | `GET /users/123/updatePassword?new=abc123`   |

---

## 🎯 Conclusão

Seguir essas práticas garante uma API mais organizada, intuitiva e segura. Evite erros comuns e adote um design **clean, escalável e padronizado** para facilitar o consumo e manutenção da API! 🚀
