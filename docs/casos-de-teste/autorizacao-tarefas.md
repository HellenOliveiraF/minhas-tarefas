# Caso de Teste: Autorização entre usuários nas tarefas

## Objetivo

Verificar se um usuário autenticado consegue acessar, editar ou deletar tarefas pertencentes a outro usuário.

## Pré-condições

- Servidor rodando em `http://localhost:3000`
- Usuário A cadastrado (`hellen@teste.com`) com pelo menos uma tarefa criada
- Usuário B cadastrado (`outro@teste.com`)

## Passos executados

1. Fazer login com o Usuário A e guardar o token.
2. Criar uma tarefa com o token do Usuário A e guardar o `id` da tarefa.
3. Fazer login com o Usuário B e guardar o token.
4. Tentar listar as tarefas com o token do Usuário B.
5. Tentar editar a tarefa do Usuário A com o token do Usuário B (`PUT /tasks/:id`).
6. Tentar deletar a tarefa do Usuário A com o token do Usuário B (`DELETE /tasks/:id`).

## Resultados esperados

- Passo 4: Lista vazia (Usuário B não vê tarefas do Usuário A)
- Passo 5: Erro `403` — "Você não tem permissão para alterar esta tarefa."
- Passo 6: Erro `403` — "Você não tem permissão para deletar esta tarefa."

## Resultados obtidos

- Passo 4: Lista vazia ✅
- Passo 5: `403 Forbidden` — "Você não tem permissão para alterar esta tarefa." ✅
- Passo 6: `403 Forbidden` — "Você não tem permissão para deletar esta tarefa." ✅

## Status

**PASSOU** — o sistema bloqueia corretamente o acesso entre usuários.
