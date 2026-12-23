# Burger Orders API

API REST para gerenciar os pedidos de uma hamburgueria, com Node.js, Express, Prisma e MongoDB.

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)

## Funcionalidades

- CRUD completo de pedidos
- Mudança de status do pedido, de `Em preparação` para `Pronto`
- Middleware que registra método e URL de cada requisição
- Middleware que responde `404` quando o pedido não existe

## Rotas

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/order` | Cria um pedido |
| `GET` | `/order` | Lista todos os pedidos |
| `GET` | `/order/:id` | Busca um pedido |
| `PUT` | `/order/:id` | Atualiza os dados do pedido |
| `PATCH` | `/order/:id` | Marca o pedido como pronto |
| `DELETE` | `/order/:id` | Remove o pedido |

Exemplo de corpo para `POST` e `PUT`:

```json
{
  "order": "X-Salada e batata média",
  "clientName": "Maria",
  "price": 45
}
```

O campo `price` é um número inteiro.

## Como executar

Requisitos: Node.js 18 ou superior e um banco MongoDB em replica set (o MongoDB Atlas já atende).

```bash
git clone https://github.com/kauacarrijo/burger-orders-api.git
cd burger-orders-api
npm install
```

Crie um arquivo `.env` na raiz com a conexão do banco:

```env
DATABASE_URL="mongodb+srv://USUARIO:SENHA@HOST/NOME_DO_BANCO"
```

Prepare o banco e inicie o servidor:

```bash
npx prisma generate
npx prisma db push
npm run dev
```

A API fica disponível em `http://localhost:3000`.

## Próximos passos

- Validar os dados de entrada e o formato do `id`
- Centralizar o tratamento de erros
- Adicionar testes automatizados

## Sobre

Projeto de estudo.
