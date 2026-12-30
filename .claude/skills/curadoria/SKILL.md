---
name: curadoria
description: Recomenda até 5 conteúdos verificados sobre um tema de estudo e salva na trilha só o que Gabriel aprovar. Use quando pedir curadoria, o que ler ou assistir sobre um tema, ou material para uma semana do roadmap.
argument-hint: <tema> [objetivo, tempo e o que já sei]
---

# Curadoria

Recomende pouco e bom. A curadoria existe para começar a estudar logo, não para colecionar links.

## 1. Entrada

São quatro informações: **tema**, **objetivo**, **tempo disponível** e **o que já sabe**.

Aproveite o que veio no pedido, em `plano/roadmap.md` e, se existir, em `trilhas/<tema>.md`. Pergunte só o que faltar e mudar a recomendação, tudo em uma mensagem. Sem resposta sobre o tempo, considere as sessões de 1 h previstas no roadmap para o tema.

Não repasse aos agentes nada sobre a empresa, projetos ou pessoas. Se o objetivo vier com isso, use uma versão genérica.

## 2. Buscar

Chame o agente `buscador` com as quatro informações e os links que já estão na trilha, para não repetir.

## 3. Avaliar

Chame o agente `avaliador` com as mesmas quatro informações e a lista completa do buscador.

Se menos de 3 opções passarem, faça **mais uma** rodada de busca, com outro ângulo. Depois disso, entregue o que houver e diga que o tema rendeu pouco.

## 4. Mostrar

Antes de responder, confira: no máximo 5 opções, todas abertas pelo avaliador e com todos os campos. Retire a que não cumprir.

Para cada opção:

> **1. [Título](link)**
> Formato · tempo · idioma · gratuita ou não
> **Por que vale:** …
> **Limitação:** …

Avise quando só a página de apresentação foi verificada. Depois, diga **por qual começar** e cite em uma linha os links descartados por não abrirem, se houver.

Termine perguntando quais entram na trilha e **pare**. Não crie nem altere arquivos nesta etapa.

## 5. Salvar, só depois da escolha

Salve apenas as opções que Gabriel escolheu de forma explícita. "Gostei" ou "interessante" não é escolha: confirme antes.

Escreva em `trilhas/<tema>.md`, em minúsculas, com hífen e sem acento. Se o arquivo já existir, acrescente sem apagar o que está lá.

```markdown
# Tema

**Objetivo:** …

- [ ] [Título](link) · formato · tempo · idioma · gratuita ou não
  - Por que está aqui: …
  - Limitação: …
  - Verificado em AAAA-MM-DD
```

Coloque primeiro o conteúdo por onde começar. Mostre o que foi salvo e não faça push.
