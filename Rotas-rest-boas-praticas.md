# Boas Práticas para Criação de Rotas REST

## Padrão de Case
O padrão recomendado para rotas REST é **kebab-case** (`/user-profiles`), pois melhora a legibilidade e é amplamente adotado. Evite **camelCase** (`/userProfiles`) ou **snake_case** (`/user_profiles`) em URLs.

## Tabela de Boas Práticas

| **Prática** | **Explicação** | **Exemplo Bom** | **Exemplo Ruim** |
|------------|--------------|---------------|--------------|
| **Usar substantivos para recursos** | Rotas devem representar recursos, não ações. | `/users` | `/getUsers` |
| **Usar plural para recursos** | Recursos são coleções, então o nome deve ser plural. | `/products` | `/product` |
| **Usar verbos HTTP corretamente** | Utilize os métodos HTTP para indicar a ação (GET, POST, PUT, DELETE). | `GET /orders` | `POST /getOrders` |
| **Evitar verbos na URL** | A ação já é determinada pelo método HTTP. | `POST /orders` | `POST /createOrder` |
| **Usar parâmetros para filtros e buscas** | Filtros e buscas devem ser passados como query parameters. | `GET /products?category=books` | `GET /products/books` |
| **Evitar IDs sensíveis na URL** | Informações sensíveis devem ser protegidas. | `GET /users/{userId}` | `GET /users/123-45-6789` (expondo SSN) |
| **Seguir uma estrutura hierárquica lógica** | URLs devem refletir a relação entre recursos. | `/users/{userId}/orders` | `/ordersByUser/{userId}` |
| **Evitar inclusão de tipo de retorno na URL** | O tipo de resposta deve ser definido no cabeçalho `Accept`. | `GET /reports/summary` | `GET /reports/summary.json` |
| **Usar status codes corretamente** | Retornar códigos HTTP apropriados para cada situação. | `404 Not Found` quando o recurso não existe | `200 OK` com mensagem de erro no corpo |
| **Evitar URLs muito profundas** | Mantenha a estrutura simples e legível. | `/users/{userId}/orders/{orderId}` | `/api/v1/users/data/orders/details/{orderId}` |
| **Evitar versões na URL, mas se necessário, usar prefixo** | O versionamento pode ser tratado no header, mas se necessário na URL, use `v1`. | `/api/v1/users` | `/api/v1.0.0/users` |
