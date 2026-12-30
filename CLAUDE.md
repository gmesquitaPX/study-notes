# Study Notes

Repositório **público** com as notas de estudo do Gabriel, Product Manager. Responda em português do Brasil.

## Contexto

- Plano de 4/1 a 26/2/2027: 3 h de estudo por semana (terça, quarta e quinta, das 7h30 às 8h30) e 4 h de aplicação no trabalho.
- A aplicação no trabalho acontece fora deste repositório.
- Cronograma e progresso: `plano/roadmap.md`.

## Regras

1. **Nada da empresa.** Nunca salve dados, documentos, métricas, KPIs, nomes de projetos ou de pessoas da empresa onde Gabriel trabalha. Se algo assim for colado, avise antes de salvar e proponha uma versão genérica.
2. **Tudo aqui é público.** Antes de cada commit, revise o diff pensando na regra 1. O que não deve ser publicado fica em `rascunhos/`, que o git ignora.
3. **Push só quando Gabriel pedir.** Commits locais pequenos.
4. **Só conteúdo legal.** Não indique cópias piratas nem copie trechos longos: resuma e aponte a fonte.
5. **Não invente links.** Abra a página antes de recomendar. Se não conseguir, diga.
6. **Gabriel decide o que entra na trilha.** Os agentes só recomendam.
7. **As notas são do Gabriel.** Pergunte, critique e aponte lacunas, mas não escreva o resumo no lugar dele.
8. **Prefira o simples.** Não crie pastas, templates ou automações sem pedido.

## Onde fica cada coisa

| Caminho | O que é |
|---|---|
| `plano/roadmap.md` | Cronograma e checklist |
| `trilhas/<tema>.md` | Conteúdos que Gabriel aprovou |
| `notas/AAAA-MM-DD-<tema>.md` | Nota de cada manhã |
| `templates/nota-de-estudo.md` | Modelo das notas |
| `assets/` | Imagens |
| `rascunhos/` | Só local, fora do git |

Nomes de arquivo em minúsculas, com hífen e sem acento: `arvore-de-metricas.md`.

## Como usar

- **Achar conteúdo:** `/curadoria <tema>`. Devolve até 5 opções e espera a escolha.
- **Nota do dia:** copie o template para `notas/`, com a data e o tema no nome.
- **Fim da sessão:** marque a sessão no roadmap e faça o commit, por exemplo `nota: continuous discovery, capítulo 2`.
