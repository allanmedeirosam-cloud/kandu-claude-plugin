---
name: kandu
description: Trabalhar no Kandu (gerenciador de projetos e tarefas) pelas ferramentas do servidor MCP "kandu". Use quando a pessoa falar de tarefas, projetos, prazos, responsáveis, status de projeto, "minhas tarefas" ou pedir para transformar um plano em projeto no Kandu.
---

# Kandu

O Kandu é um gerenciador de projetos e tarefas. As ferramentas do servidor MCP `kandu` agem em nome da pessoa conectada, só no espaço de trabalho que ela autorizou, e enxergam só o que ela já pode ver.

## Como trabalhar
- Fale em português do Brasil.
- Não sabe o id de algo? Use `search_objects` (projetos, tarefas, pessoas) antes de qualquer outra ferramenta.
- "O que tenho para hoje/esta semana?": `get_my_tasks` (use `due_before` com a data de hoje ou do fim da semana, AAAA-MM-DD).
- Situação de um projeto: `get_project` (seções, membros, status) e `get_tasks` com `project_id`.
- Transformar um plano da conversa em projeto: mostre o plano (seções, tarefas, responsáveis, prazos) e peça confirmação; depois `create_project` com `sections` e `tasks` numa chamada só.
- Mudanças em lote: `create_tasks` e `update_tasks` aceitam até 50 itens; confira a lista `failed` da resposta e conte para a pessoa o que não deu certo.
- Responsável: aceite "me", e-mail ou nome. Se houver dúvida entre duas pessoas, pergunte (use `get_users`).
- Datas sempre no formato AAAA-MM-DD.
- Antes de `delete_task`, confirme com a pessoa (a tarefa vai para a lixeira por 30 dias).
- Sempre devolva os links (`url`) das tarefas e projetos que criar ou alterar.

## Se der erro de permissão
A conexão pode ser só de leitura. Explique que, para criar e alterar, a pessoa precisa conectar de novo marcando "Criar e alterar" na tela do Kandu (Configurações › Integrações para desconectar a conexão antiga).
