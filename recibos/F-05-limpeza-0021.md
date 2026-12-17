# Recibo F-05 — limpeza aprovada (7 jobs) e a OKA-0021 no caderno

Executado em 2026-12-17T02:00Z (16/12 23:00 BRT), modo manual, sem reinício e sem mensagem a
nenhuma família. Sem telefone, nome de pessoa, token ou caminho de chave.

## 1. Backup antes de mexer

`openclaw cron list --all --json > /data/backups/cron-antes-f05.json` — 80 jobs, 180 KB. É o
estado exato de antes; dá para recriar qualquer um dos apagados a partir dele.

## 2. Os 7 jobs apagados

| id       | o que era                | enabled | nunca rodou |
|----------|--------------------------|---------|-------------|
| 15882dda | heartbeat, família 0001  | false   | sim         |
| 2685cbb4 | heartbeat, prospectai    | false   | sim         |
| 708f920c | heartbeat, família 0002  | false   | sim         |
| 7618fbdd | heartbeat, main          | false   | sim         |
| e0e1fe7f | heartbeat, família 0003  | false   | sim         |
| 480a8e3e | rotina agenda 7h (0016)  | false   | sim         |
| 5162deb2 | rotina agenda 7h (0013)  | false   | sim         |

Os sete responderam `{"ok": true}`. **Contagem: 80 → 73** (confirmado em `cron list --all`), sem
nenhum `heartbeat-*` e sem os dois ids restantes.

## 3. OKA-0021 no caderno

- `dados/financas.modo`: `planilha` → `caderno` (backup `financas.modo.bak-20261217-0158-f05`).
- `dados/financas.db` **já existia** (69.632 bytes de 29/11, mesmo tamanho do molde
  `modelo-familia/novo/dados/financas.db`) — nada foi copiado, nada foi sobrescrito.
- `dados/caderno.db` também já estava lá (81.920 bytes).

## 4. A prova

`scripts/financas.sh resumo 2026-12` dentro do workspace-0021:

```
OK 12/2026
Receitas R$ 0,00 · Despesas R$ 0,00 · Aplicações líquidas R$ 0,00
Sobra R$ 0,00 (- guardado)
Top: sem despesas
```

rc 0. (O argumento é `AAAA-MM`: `202612` sem hífen responde `ERRO: uso: resumo AAAA-MM`, rc 2.)

## 5. O diff do modelo — e o que ele mostrou

`bin/aplicar-modelo.sh familia-0021 --sim` listou **duas** mudanças, e não uma:

1. `AGENTS.md` 40.589 → 42.786 caracteres — e a única alteração está no bloco de finanças:
   `<!-- modelo:financas -->` (planilha) sai e entra `<!-- modelo:financas-caderno -->`. É
   exatamente a seção de finanças, como o bloco previa.
2. `templates/fixar_contato.json` — é a troca "Agora não" → "Sair" feita no F-02, e ela aparece
   como `regra N-31 TRAVA: templates/fixar_contato.json (alterado)`, o **único** item estrutural.

Aplicado com `--confirmar --agora`:

- carimbo **2026-12-16#88040e75**, aplicado em **16/12 22:59:27 BRT**;
- backup em `workspace-0021/backups/modelo-20261216-225927`;
- selo de 56 arquivos e 24 blocos; AGENTS.md agora traz `<!-- modelo:financas-caderno -->` (linha
  126) e a prova acima rodou de novo com o mesmo "OK 12/2026".

## 6. Duas consequências que ficam registradas

- **A 0021 é a única família no carimbo novo** (88040e75). As outras 17 seguem em 461d419c, e a
  troca do template (F-02) faz **todas** apresentarem o mesmo TRAVA do N-31: conferido na 0012 —
  `AGENTS.md sem mudança`, só o template alterado, TRAVA. Ou seja: a fase 1 automática do modelo
  não vai aplicar sozinha em família nenhuma até alguém decidir o que fazer com o template.
- **O job `modelo-agents-familia-0021` continua lá** (enabled, próxima execução 17/12 06:30Z), mas
  não há `workspace-0021/dados/modelo-pendente/` — a execução será vazia. Não foi apagado.
