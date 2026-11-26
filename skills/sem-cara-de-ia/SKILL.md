---
name: sem-cara-de-ia
description: Use ao criar ou mudar qualquer interface (página, landing, dashboard, componente, tela de app) para que o resultado não tenha cara de template gerado por IA. Define uma direção visual antes de codar e evita os vícios visuais típicos de IA.
---

# Sem cara de IA

Interface gerada por IA é reconhecida em 1 segundo: gradiente roxo-azul, card com sombra enorme, emoji em todo título, ícone em círculo colorido em cima de cada feature e texto de marketing vazio. Esta skill existe pra evitar isso.

## 1. Antes de escrever código: escolha uma direção

Escreva em 3 linhas, antes de codar, e siga até o fim:

- **Referência de estilo:** UMA direção clara. Exemplos: editorial (tipografia grande, muito branco, régua fina), brutalista (bordas pretas, cores chapadas, sombra dura deslocada), dark minimal (preto real, 1 cor de destaque), papel/kraft (bege, serifa, textura sutil), terminal (monoespaçada, verde/âmbar), suíço (grid rígido, Helvetica-like, vermelho).
- **Paleta:** no máximo 1 cor de fundo, 1 cor de texto e 1 cor de destaque, mais 1 ou 2 neutros. Anote os valores hex.
- **Par de fontes:** 1 fonte de título com personalidade e 1 de texto legível. Nunca use só a fonte padrão do sistema ou Inter em tudo sem motivo.

Se o usuário já tem identidade visual (cores, fontes, logo, site atual), ela vence tudo isto.

## 2. Vícios proibidos (a não ser que o usuário peça)

- Gradiente roxo/azul/rosa como fundo ou em botões "porque fica moderno".
- Emoji em títulos, botões e itens de menu.
- Ícone dentro de um círculo colorido em cima de cada card de feature.
- Três cards iguais lado a lado com ícone, título e frase genérica.
- Sombras grandes e borradas em tudo; `rounded-2xl` em todo elemento.
- Textos vazios: "Supercharge your workflow", "Unlock your potential", "Seamless experience", "Revolucione seu...", lorem ipsum.
- Glassmorphism e blur sem motivo.
- Número de "estatística" inventado ("10k+ usuários felizes") quando o projeto não tem esse dado.
- Centralizar tudo. Página inteira centralizada é a assinatura de template.

## 3. O que fazer no lugar

- **Hierarquia por tamanho e peso**, não por cor: um título realmente grande, o texto de apoio bem menor.
- **Escala de espaçamento fixa** (ex.: 4, 8, 16, 24, 40, 64 px) usada de forma consistente.
- **Alinhamento à esquerda** como padrão; centralize só o que tem motivo.
- **Um elemento memorável por tela:** uma tipografia gigante, uma ilustração, uma foto real, um detalhe de borda. Só um.
- **Texto real e específico** do produto. Se não souber, pergunte ou escreva algo concreto e marque `[TROCAR]`.
- **Estados de verdade:** vazio, carregando, erro, hover e foco visível.
- **Contraste legível** (texto sobre fundo com contraste de pelo menos 4.5:1).
- **Responsivo de verdade:** confira em 375px, 768px e 1280px; nada de texto vazando nem card esmagado.

## 4. Checklist antes de entregar

Releia a tela e responda:

1. Se eu tirar o logo, alguém diria "isso foi feito por IA"? Se sim, volte à seção 2.
2. A paleta tem mais de 3 cores principais? Corte.
3. Tem algum emoji, gradiente ou ícone-em-círculo que ninguém pediu? Remova.
4. Todo texto diz algo específico deste produto?
5. Funciona em tela de celular?

Ao entregar, diga em 1 linha qual direção visual foi usada, para o usuário poder pedir outra.
