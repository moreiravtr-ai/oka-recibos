# M-09 — as médias que existem hoje (levantamento só de leitura)

**Data:** 20/12/2026 · **Status: LEVANTAMENTO** — nada foi escrito. Fontes lidas em modo `ro`:
`workspace/dados/financas.db` (finanças da casa, modo **caderno**) e a aba `Abastecimentos` da
planilha `casa` (`1SFhNvKLvCgX8b98dp2WrgXSp5Shr72mXIbd8Br2bTdY`, modo **planilha** — `veiculos.modo`),
lidas com `gog sheets get --render=UNFORMATTED_VALUE`. Contexto: M-08c.

---

## 1. Finanças — últimos 12 meses

Não há 12 meses. **Há 2 meses, nenhum completo.** O banco começa em 09/11/2026.

### 1.1 Total por mês (não apagados)

| mês | lançamentos | total | janela com lançamento | dias com lançamento |
|---|---|---|---|---|
| 2025-12 … 2026-10 | 0 | — | — | — |
| 2026-11 | 59 | **R$ 2.737,93** | 09/11 → 26/11 | 16 de 30 |
| 2026-12 | 2 | **R$ 370,72** | 19/12 → 20/12 | 2 de 20 (até hoje) |

- Soma total: **R$ 3.108,65** em 61 lançamentos (2 apagados ficam fora: `apagado_em` não nulo).
- Tipo: 61 despesas, 0 receitas. `por`: Vitor 52, Camila 9. `origem`: WhatsApp 61.
- O mês de novembro tem uso real e diário (09–26/11: 3, 13, 9, 2, 1, 2, 8, 1, 1, 2, 6, 1, 2, 3, 4, 1),
  **não** é importação em bloco. Entre **27/11 e 18/12** não há nada (22 dias de buraco).
  Dezembro tem **só dois abastecimentos** (R$ 69,90 em 19/12 e R$ 300,82 em 20/12) — os dois do teste
  do carro.

### 1.2 Média mensal — as três contas, e por que nenhuma serve

| conta | resultado | por que não serve |
|---|---|---|
| soma ÷ meses corridos (41 dias = 1,35 mês) | R$ 2.307,98 | mistura um mês cheio com um mês de 2 dias |
| média dos meses com dado (÷ 2) | R$ 1.554,33 | o mesmo defeito, com peso igual para 59 e 2 lançamentos |
| média diária de novembro (R$ 2.737,93 ÷ 18 dias) × 30 | R$ 4.563,22 | um mês só, e o período 09–26/11 é o começo do uso |

**Conclusão honesta:** hoje **não existe** média mensal. Nenhum mês fechado. O primeiro mês
candidato é **12/2026** (fecha em 31/12) e só entra se até lá houver lançamento regular — com o
ritmo atual (2 lançamentos em 20 dias) ele também não entra. Uma média com 3 meses
(jan–mar/2027) é o mais cedo que daria uma tendência defensável.

### 1.3 Média por categoria nos meses **com** lançamento

| categoria | 11/2026 | 12/2026 | média (só meses com valor) |
|---|---|---|---|
| Transporte | 822,85 | 370,72 | 596,79 |
| Alimentação fora | 585,50 | — | 585,50 |
| Assinaturas | 377,98 | — | 377,98 |
| Outros | 338,08 | — | 338,08 |
| Lazer e viagens | 270,90 | — | 270,90 |
| Mercado | 168,41 | — | 168,41 |
| Impostos e tarifas | 89,00 | — | 89,00 |
| Presentes e doações | 85,21 | — | 85,21 |

25 categorias cadastradas; **8** com lançamento. As médias da última coluna são, na prática, o
valor de novembro — só Transporte tem dois meses. Dentro de Transporte: 11/2026 = **822,85**, sendo
607,81 sem subcategoria (NuTag/Uber/pedágio e **os R$ 218,58 do posto em 21/11**) + 215,04 em
Combustível (23/11); 12/2026 = **370,72**, todo em Combustível (69,90 + 300,82).

## 2. Veículo — Commander (CVM1C14), a aba `Abastecimentos`

### 2.1 Os quatro abastecimentos que existem

| linha | data | km no painel | litros | R$/L | valor | cheio | média calculada | km/l **real** |
|---|---|---|---|---|---|---|---|---|
| 2 | 21/11/2026 | 10.632 | **(vazio)** | — | 218,58 | Sim | — | — (sem litros) |
| 3 | 23/11/2026 | 10.957 | 35,9 | 5,99 | 215,04 | Sim | **9,05** | **9,05** (325 km ÷ 35,9 L) ✅ |
| 4 | 19/12/2026 | 13.043 | 10,0 | 6,99 | 69,90 | **Não** | — | — (não cheio) |
| 5 | 20/12/2026 | 13.093 | 49,4 | 6,089 | 300,7966 | Sim | **35,96** | **inválida** (falta combustível) ❌ |

- **Odômetro:** 13.093 km (linha 5, 20/12). Primeiro registro: **21/11/2026**, 10.632 km.
- **Total desde o início:** R$ 804,32 em 4 abastecimentos · 95,3 L · média geral **22,5 km/l**
  (o script não usa esta média geral para nada além de exibir; ela soma litros que existem).
- Por mês: 11/2026 = R$ 433,62 · 2 abastecimentos · 35,9 L · média 9,1 km/l;
  12/2026 = R$ 370,70 · 2 abastecimentos · 59,4 L · média **36,0 km/l**.
- O abastecimento de **21/11 não tem litros** (tem valor), então ele serve como **base de km** de um
  tanque cheio, mas não entra na conta de litros.

### 2.2 De onde vem o 36,0 km/l e por que está errado

A coluna M da planilha faz a conta certa **pelo método**: km desde o último tanque cheio (col. K) e
litros desde o último tanque cheio (col. L). Na linha 5: `(13.093 − 10.957) ÷ (10 + 49,4) = 2.136 ÷
59,4 = 35,96`. A fórmula está certa; **o dado é que está furado**: entre 23/11 e 19/12 o carro
rodou 2.136 km e só 10 L foram lançados, porque os abastecimentos do meio nunca entraram (Vitor
disse isso na conversa: "eu provavelmente esqueci de lançar"). O script calcula, exibe e **não avisa**
que o número é impossível para um Commander (o de novembro deu 9,1 km/l).

### 2.3 Desde quando a média é honesta

A média por trecho só é honesta entre **dois tanques cheios consecutivos com litros lançados**.

- Honesta hoje: **uma só** — 23/11 (9,05 km/l), porque 21/11 (cheio, com km) → 23/11 (cheio, 35,9 L)
  e o único trecho sem lançamento no meio é nenhum.
- O tanque cheio de **20/12 (13.093 km, 49,4 L)** é a **nova base**. A média do carro volta a ser
  honesta **no próximo tanque cheio** que entrar com km e litros: a conta será
  `(km do próximo − 13.093) ÷ litros desde 20/12`.
- Até lá, o que se pode dizer é o gasto (R$), nunca km/l.

### 2.4 O que já existe para "começar a lançar as médias"

1. A fórmula certa, na planilha: `Km do último tanque cheio` (K), `Litros desde o último tanque
   cheio` (L) e `Média (km/l)` (M) — o método está implementado e é o correto.
2. A base nova: 20/12, tanque cheio, 13.093 km, 49,4 L.
3. O campo `Tanque cheio?` (Sim/Não) respeitado: linha 4 (Não) fica sem média, mas os 10 L dela
   entram em "litros desde o último cheio".
4. No script: `veiculo.sh gasto <veículo> [AAAA-MM]` e `ver <veículo>` mostram gasto, litros e média;
   `--cheio`, `--km`, `--litros`, `--preco|--valor` são aceitos.

### 2.5 O que está errado ou ruidoso (medido)

| # | problema | evidência |
|---|---|---|
| 1 | **Combustível "Flex" é recusado**, mas é o combustível cadastrado do carro | a pendência P12 morreu em `ERRO: combustível 'Flex' inválido. Opções: Gasolina, Etanol, Diesel, GNV` (rc 64); o carro está cadastrado como Flex |
| 2 | **A pendência que falha no meio deixa parte feita** | a própria mensagem diz `(o que veio antes do erro ficou feito)`. Aqui não sobrou linha duplicada — 4 abastecimentos e 4 lançamentos de combustível, um por abastecimento (21858 em 21/11 sem subcategoria, 21504, 6990 e 30082 em Transporte/Combustível) — mas é sorte de ordem, não garantia |
| 3 | **Litros foram deduzidos, não medidos** | Vitor mandou `Total R$300,82 / Valor R$6,09`; o agente dividiu e lançou **49,40 L** como se fosse medição (`≈49,40 L` na pergunta, exato na gravação) |
| 4 | **O valor gravado não é o valor informado** | entrou 300,7966 em vez de 300,82 (o script recalcula pelo preço) — R$ 0,02 de diferença, mas o dado diverge da nota |
| 5 | **Média impossível é exibida sem alerta** | 36,0 km/l para um Commander que faz 9,1; o agente desconfiou sozinho e registrou, o sistema não |
| 6 | **Primeiro abastecimento sem litros** | linha 2 (21/11, R$ 218,58): sem litros, nunca entra na conta de consumo |
| 7 | **Nenhuma marcação de "trecho sem lançamento"** | não há como dizer "ignore o que veio antes de 20/12"; o pedido do Vitor ("começar o histórico hoje") não tem caminho — virou sugestão no `sugestoes.jsonl` |
| 8 | **O `gasto` mistura litros de meses** | 12/2026 = 59,4 L para 2 abastecimentos, sendo 49,4 do dia 20 e 10 do dia 19 (não cheio) |

### 2.6 O que deveria ser editável

- **Combustível**: aceitar o valor cadastrado do veículo (`Flex`) ou oferecer a lista no cadastro do
  carro; hoje o cadastro diz Flex e a gravação recusa Flex.
- **Litros**: ou pede litros, ou aceita total+preço e **marca o valor como derivado** (`≈`) na
  planilha, para não virar medição na conta da média.
- **Base de histórico**: um campo "contar a média a partir de" (data/tanque) ou marcar o
  abastecimento como `base` — resolve o pedido do §2.5.7 sem apagar rastro.
- **Trecho sem lançamento**: marcar o abastecimento como "não fecha com o anterior" (o método já tem
  `cheio`; falta a marca do buraco).
- **Alerta de média implausível**: comparar com a média do próprio carro e avisar antes de exibir
  (ex.: > 1,5× a média histórica).
- **Pendência atômica**: `pendencia.sh sim` não deveria deixar metade feita quando o script sai != 0.
- **Lançamento do comprado na lista de compras**: `compras.json` não guarda o que foi comprado —
  "marca como comprado" apaga a linha sem rastro (visto no M-08c).

## 3. Para o M-09 — o que isso implica

1. **Finanças**: qualquer tela de "média mensal" hoje mostraria um número que não existe. O honesto
   é **"desde 09/11/2026, 61 lançamentos, R$ 3.108,65"** e nada de média até fechar um mês.
2. **Veículo**: a média só vale por trecho entre tanques cheios; a única histórica é 9,05 km/l (23/11)
   e a próxima só a partir do tanque de 20/12.
3. **O motor de média não é o problema** — as fórmulas da planilha estão certas e o `veiculo.sh gasto`
   responde. O que falta é **marca de base**, **validação de combustível** e **litros medidos**.
