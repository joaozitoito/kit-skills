# [NOME DO PROJETO]

<!--
Este arquivo é o "manual do projeto" pra IA. O Claude Code lê ele sozinho em toda conversa
(pro Codex, salve uma cópia com o nome AGENTS.md).
Preencha as partes entre [colchetes] e apague o que não se aplica. Curto e direto funciona melhor:
cada linha aqui é lida em TODA mensagem, então não escreva textão.
-->

## O que é

[1 a 2 frases: o que o projeto faz e pra quem. Ex.: "App de agendamento pra barbearia; clientes marcam horário e o barbeiro vê a agenda do dia."]

## Stack

- [Ex.: Next.js 15 (App Router) + TypeScript]
- [Ex.: Tailwind CSS]
- [Ex.: Supabase (banco + login)]
- [Ex.: deploy na Vercel]

## Comandos

- Rodar local: `[npm run dev]`
- Testes: `[npm test]`
- Lint/tipos: `[npm run lint]` / `[npx tsc --noEmit]`
- Build: `[npm run build]`

## Onde fica cada coisa

- `[src/app/]` — [páginas e rotas]
- `[src/components/]` — [componentes reutilizáveis]
- `[src/lib/]` — [funções de acesso ao banco e utilidades]
- [arquivo/pasta importante] — [o que tem lá]

## Regras do projeto

- [Ex.: componentes em PascalCase, um por arquivo]
- [Ex.: toda chamada ao banco passa por src/lib/db.ts, nunca direto no componente]
- [Ex.: textos da interface em português]
- [Ex.: usar as cores do tailwind.config, nunca cor solta no código]

## Nunca faça

- Não commitar nem mostrar o conteúdo de `.env` ou chaves de API.
- Não instalar dependência nova sem me perguntar antes.
- Não apagar nem reescrever arquivos inteiros quando uma edição resolve.
- Não mexer em [pasta/arquivo sensível, ex.: migrations já aplicadas].
- [outra regra que a IA já quebrou e te deu raiva]

## Como trabalhar comigo

- Faça a menor mudança que resolve. Não refatore o que eu não pedi.
- Se o pedido estiver ambíguo, pergunte antes em 1 frase.
- Depois de mudar código, rode [o lint/os testes] e só me diga se algo falhou.
- Resposta final curta: o que mudou e onde.

## Estado atual

<!-- atualize de vez em quando: é o que mais evita a IA inventar coisa que já existe -->
- Pronto: [ex.: login, cadastro, lista de horários]
- Em andamento: [ex.: tela de pagamento]
- Bugs conhecidos: [ex.: horário duplica quando clica 2x no botão]
