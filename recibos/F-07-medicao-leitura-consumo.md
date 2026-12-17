# Recibo F-07 — o que o Oká lê e o que a Meta cobra

Executado em 2026-12-17T02:05Z–02:25Z (16/12 23:05–23:25 BRT). Só leitura na Meta e nos bancos;
nada de cron, nada de mensagem, nada de reinício. Sem telefone, token ou caminho de chave.

## A · Sonda de custo

- Versão da Graph usada pelo shim: **v21.0** (`API` em `/data/.local/bin/oka-cloudapi.py`,
  processo vivo pid 40608); WABA **1689952619451774**.
- Token: **WA_TOKEN** de `/data/.local/etc/oka-cloudapi.env`, o mesmo do shim, mandado só no
  cabeçalho `Authorization`. Não aparece em argv, URL, log ou tela.
- `GET /{WABA}/conversation_analytics?start=…&end=…&granularity=DAILY&metric_types=COST,CONVERSATION`
  → **HTTP 400, code 100, "Tried accessing nonexisting field (conversation_analytics)"**.
  Repetido em **v20.0, v21.0, v22.0, v23.0 e v24.0**: o campo não existe nesta WABA em versão
  nenhuma. Também não existe `/analytics` (mesmo 400). Ou seja: o JSON "por categoria" que a spec
  esperava desse endpoint **não vem** dele.
- `GET /{WABA}/pricing_analytics?…&metric_types=VOLUME` → **HTTP 200**
  (`data_points: [{start, end, volume: 51}]` na janela 16/12 03:00Z → agora). A categoria e o
  custo, que a spec queria do outro endpoint, saem daqui com `dimensions`:
  `fields=pricing_analytics.start(…).end(…).granularity(DAILY).dimensions(PRICING_CATEGORY,PRICING_TYPE)`
  — o mesmo caminho que o `bin/oka-meta-custo.sh` já usava.
- Moeda da conta: **BRL**.

## B · Leitura real por família (C160), 7 dias

`bin/oka-leitura.py` (python3, só stdlib; o `zstd` dos eventos sai pelo `node`, como no
`oka-custo-claude.sh`) lê `agents/*/agent/openclaw-agent.sqlite` em `mode=ro` e grava
`dados/leitura/2026-12-16.json`.

Definições: **msgs** = mensagens recebidas da família (`message_role=user`); **turnos** = mensagens
do agente; **read** = turnos com bloco `toolCall` de nome `read`; **%** = read / turnos.

| família  | msgs | turnos | read | read% |
|----------|-----:|-------:|-----:|------:|
| OKA-0001 |   50 |    157 |    7 |  4,5% |
| OKA-0002 |   27 |     69 |    3 |  4,3% |
| OKA-0008 |   19 |     69 |    5 |  7,2% |
| OKA-0014 |   19 |     62 |    8 | 12,9% |
| OKA-0021 |    9 |     40 |    1 |  2,5% |
| OKA-0025 |    3 |     11 |    1 |  9,1% |
| OKA-0018 |    3 |      9 |    0 |  0,0% |
| OKA-0009 |    3 |     11 |    1 |  9,1% |
| OKA-0016 |    1 |      2 |    0 |  0,0% |
| demais (0003, 0010, 0011, 0012, 0013, 0017, 0022, 0023, 0024) | 0 | 0 | 0 | 0% |
| **TOTAL** | **134** | **430** | **26** | **6,0%** |

**Sanidade de 48 h: 99 turnos, 7 com read = 7,1%** — idêntico ao 7 de 99 da F-01.

## C · Medidor de consumo

`bin/oka-whatsapp-consumo.sh` (POSIX sh), dia fechado em Brasília, grava
`dados/consumo-meta/<dia>.json` e imprime uma linha:

```
2026-12-15 · marketing 0 · utility 2 · total 30
2026-12-16 · marketing 17 · utility 3 · total 51
```

**A conferência pedida:** 16/12 deu **17 marketing por R$ 5,4689** — 17 × R$ 0,3217 = R$ 5,4689.
**Bate exatamente: diferença R$ 0,0000.** O dia fechou em R$ 5,5739 no total (utility 3 ×
R$ 0,0350 = R$ 0,1050; service 31 de graça).

## O que o disco não bateu com a spec (e como ficou)

1. **`conversation_analytics` não existe** (acima) — a sonda de custo por "conversa" não pôde ser
   feita; o custo por categoria veio do `pricing_analytics`.
2. **`workspace/config/familia.json` (OKA-0001) não tem a chave `agente`** — sem derivar do nome do
   workspace, ela desaparecia da contagem e a sanidade de 48 h media 59 turnos em vez de 99. O
   script agora deriva (`workspace` → `familia`, `workspace-XXXX` → `familia-XXXX`).
3. **`codigo_cliente` é inconsistente**: 10 famílias com "OKA-00xx", 8 com "00xx". O script
   normaliza para OKA-00xx; o dado no disco continua como está (não mexi).
4. **O arquivo caiu em `dados/leitura/2026-12-16.json`**, não em `2026-12-17.json`: o dia do nome
   é o de Brasília, como todo o resto do servidor. É o mesmo instante — só o rótulo do dia.
5. **Já existe um medidor de custo parecido**: `bin/oka-meta-custo.sh` (cron 00:15) grava
   `dados/meta-custo.jsonl` com as mesmas dimensões. O script novo pede só o dia, escreve um JSON
   por dia e imprime uma linha — mas os dois batem na mesma porta. Consolidação fica para você.

## O que NÃO foi testado

- `conversation_analytics` (não existe) e qualquer métrica de "conversa" por categoria.
- **Entrega/leitura do lado da Meta**: a Graph não expõe "quem abriu"; o `read` medido aqui é a
  ferramenta do agente, não o visto-azul.
- O dia 17/12 (não fechou) e o fechamento de hoje (16/12 ainda correndo até 23:59 BRT).
- Nada de cron foi criado, nenhuma mensagem saiu e nada reiniciou.
