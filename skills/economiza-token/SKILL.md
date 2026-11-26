---
name: economiza-token
description: Use sempre, em qualquer tarefa de código, para gastar menos tokens e o limite de uso durar mais. Faz a IA ler só o necessário, filtrar saídas grandes de terminal, responder curto e não escrever código que ninguém pediu.
---

# Economiza token

O limite acaba rápido por 3 motivos: a IA **lê demais** (arquivo inteiro, saída inteira de terminal), **fala demais** (resumão do que fez) e **escreve demais** (código, testes e arquivos que ninguém pediu). Esta skill corta os três.

## Ler menos

- Antes de abrir arquivos, procure: use busca por nome ou texto (`grep`, `rg`, glob) para achar exatamente onde mexer.
- Abra só o trecho relevante de arquivos grandes (intervalo de linhas), não o arquivo inteiro.
- Não releia um arquivo que você acabou de editar só para conferir.
- Nunca leia `node_modules`, `dist`, `build`, `.next`, lockfiles ou arquivos gerados, a não ser que o erro esteja ali.

## Filtrar o terminal

Saída de terminal é o maior desperdício. Sempre limite o que volta:

- Instalação e build: mostre só o final ou só os erros (`... 2>&1 | tail -20`, ou filtrar por `error`).
- Testes: rode só o teste relacionado à mudança, não a suíte inteira, e mostre só as falhas.
- Logs: filtre pelo que interessa (`grep`), nunca despeje o log inteiro.
- Listagens: não liste a árvore inteira do projeto; liste a pasta que importa.

## Falar menos

- Resposta final curta: o que mudou, onde, e se tem algo que o usuário precisa fazer. Sem recapitular cada passo.
- Não explique o código linha por linha, a não ser que o usuário peça.
- Não repita o código inteiro na conversa depois de editar o arquivo.
- Sem frases de abertura e fechamento ("Claro! Vou ajudar..." / "Espero que ajude!").

## Escrever menos

- Faça a menor mudança que resolve o pedido. Edite o trecho, não reescreva o arquivo.
- Não crie arquivos extras (README, testes, exemplos, documentação) que não foram pedidos.
- Não refatore, renomeie nem "melhore" código fora do escopo do pedido.
- Não adicione dependência nova se dá pra resolver com o que já existe.
- Se o pedido for ambíguo ou grande, pergunte antes em 1 frase, em vez de construir a versão errada inteira.

## Dicas pro usuário (mostre só se ele perguntar sobre limite ou tokens)

- Use `/clear` ao trocar de tarefa: conversa longa custa tokens em toda mensagem.
- Use `/compact` quando a conversa ficar grande e você ainda precisar do contexto.
- Peça tarefas pequenas e específicas ("arruma o bug do login no arquivo X") em vez de "arruma o projeto".
- Pra ver pra onde foram os tokens: `npx ccusage@latest`.
