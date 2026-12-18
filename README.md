# Minhas Tarefas

Sistema de gerenciamento de tarefas.

## Tecnologias

- **Backend:** Node.js, Express, Prisma ORM, SQLite
- **Autenticação:** JWT (jsonwebtoken), bcrypt
- **Testes de API:** Postman Collection + Newman
- **Documentação:** Markdown

## Como rodar o projeto

### Pré-requisitos

- Node.js instalado
- Git

### 1. Clone o repositório

```bash
git clone https://github.com/HellenOliveiraF/minhas-tarefas.git
cd minhas-tarefas/backend
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure o ambiente

Crie o arquivo `.env` na pasta `backend` com:

```env
DATABASE_URL="file:./dev.db"
JWT_SECRET="minhas-tarefas-chave-super-secreta-123"
```

### 4. Rode as migrações do banco

```bash
npx prisma migrate dev
npx prisma generate
```

### 5. Suba o servidor

```bash
npm run dev
```

O servidor estará rodando em `http://localhost:3000`.

## Documentação da API

Com o servidor rodando, a documentação interativa (Swagger) está disponível em:

http://localhost:3000/api-docs

## Como rodar os testes

Com o servidor rodando, abra outro terminal na raiz do projeto e execute:

```bash
newman run tests/minhas-tarefas.postman_collection.json
```

A suíte executa 6 requisições e 12 asserções, cobrindo cadastro, login, CRUD de tarefas.

## Estrutura do repositório

```
minhas-tarefas/
├── backend/          # Código do servidor (Node.js + Express + Prisma)
├── docs/             # Documentação de casos de teste
│   └── casos-de-teste/
└── tests/            # Suíte de testes de API (Postman + Newman)
```

## O que já foi testado

- Cadastro de usuário (cenário positivo e negativo: e-mail duplicado)
- Login e geração de token JWT
- CRUD de tarefas (criar, listar, editar, deletar)
- Autorização entre usuários (usuário B não pode editar/deletar tarefa do usuário A → 403)

## Status

Backend completo e testado. Próximos passos: frontend.
