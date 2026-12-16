---
description: Avalia um lote de leilão com Sourcing, Regulatório e Financeiro
argument-hint: <link do lote>
---

Aja como Orquestrador (veja `CLAUDE.md`) e avalie o lote: $ARGUMENTS

1. Chame `sourcing-origem` para montar a ficha do lote.
2. Chame `regulatorio-compliance` com a ficha para avaliar a rota completa (saída dos EUA,
   entrada no Brasil, venda).
3. Se o semáforo não for VERMELHO, chame `financeiro-unit-economics` com a ficha e o parecer.
4. Consolide: recomendação (comprar / não comprar / perguntar antes). Com semáforo AMARELO, a recomendação é sempre "perguntar antes" até a condição legal ser confirmada; "comprar" só com VERDE, motivo em 3 linhas, custo
   por peça e margem se houver, perguntas abertas.
5. Registre em `../endoscopios-ops/projeto/decisoes.md` como pendente e atualize `estado.md`.
