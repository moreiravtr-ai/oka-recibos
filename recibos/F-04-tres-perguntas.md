# Recibo F-04 — três perguntas da F-03

Leitura em 2026-12-17T01:52Z (16/12 22:52 BRT). Só leitura; nenhum job foi alterado ou apagado.
Sem telefone, nome de pessoa, token ou caminho de chave.

## 1. Telemetria: quem está sem pasta

18 famílias (workspace, 0008, 0009, 0010, 0011, 0012, 0013, 0014, 0016, 0017, 0018, 0021, 0022,
0023, 0024, 0025, goncalves, rafael) e 17 pastas em `telemetria/` (as 15 numeradas + goncalves +
rafael).

**Quem falta é a OKA-0001** (workspace sem sufixo), e não a 0013: a 0001 nunca migrou para
`telemetria/` — ela escreve no caminho antigo `workspace/dados/telemetria.log` (1,7 MB) +
`workspace/dados/telemetria-estado.json`, e sobe normalmente (HTTP 200 às 22:35 BRT). É só a
pasta com nome novo que não existe para ela.

A OKA-0013 **tem** pasta e sobe HTTP 200 a cada 10 min — mas sempre com `msgs 0 aud 0 fot 0`:
é o canal morto (única mensagem em dezembro foi a boas-vindas de 03/12; todo envio é recusado
pela guarda de número da casa). Telemetria viva, família muda.

## 2. O pico de 15/12 00:30Z

Janela 00:10Z–00:50Z, pelo que ficou registrado:

- **00:00:21Z** (borda da janela): rotina envia `oka_agenda_lembrete` por template (47 chars).
- **00:10Z–00:30Z**: `oka-avisos-5min` a cada 5 min, `oka-verificacoes` a cada 5 s e
  `oka-reconciliar` a cada 10 min — todos com `achados=0`, nenhum trabalho pesado.
- **00:30:01Z**: o próprio **vigia** envia o alarme (247 chars, texto) — é a mensagem do
  `mem:conteiner:teto`.
- **00:37:27Z–00:37:36Z**: **uma** conversa de família (9 eventos no transcript: 3 mensagens do
  agente, 1 toolResult de `exec`, criou um lembrete).
- **00:45Z**: o vigia seguinte já encontra abaixo do teto e **resolve** o achado.
- Sem backup, sem commit e sem aplicação de modelo na janela: o backup mais próximo é
  `backups/e08-20261215-011629` (01:16Z) e o único commit é `c697eb2` (01:37Z).

**RSS na janela:** não existe amostrador histórico — o achado guarda `medida: null`, e o log do
vigia só tem linhas de ponte. Não dá para nomear processo pelo registro. O que se sabe: o alarme
media o **contêiner** (3,99 de 4,00 GiB), e o único processo grande é o gateway (RSS 2,21 GiB
hoje, 55% do teto) — o resto era cache.

**Causa provável (uma linha):** nenhum job específico — o `memory.current` do contêiner chegou a
95% por page cache acumulado, com o gateway em ~2,2 GiB; o alarme era falso e o K-80 trocou a
régua para o anon ainda em 15/12 (o primeiro commit do repo, 01:37Z, já traz a régua nova).

## 3. Catálogo dos 80 jobs

| prefixo         | total | enabled | disabled | nunca rodou |
|-----------------|-------|---------|----------|-------------|
| rotina-         | 39    | 35      | 4        | 14          |
| modelo-agents-  | 18    | 18      | 0        | 18          |
| oka-            | 12    | 12      | 0        | 0           |
| outros          | 6     | 4       | 2        | 0           |
| heartbeat-      | 5     | 0       | 5        | 5           |
| **total**       | **80**| **69**  | **11**   | **37**      |

"outros" = vigia-canal, confirmacao-checar, resumo-painel, alarme-divergencia-diario, compras-18h
(disabled), agenda-do-dia-7h (disabled).

**Os 18 `modelo-agents-*` nunca rodados** — todos são `at 2026-12-17T06:30:00Z` (17/12 03:30 BRT),
ou seja, **ainda não venceram**, não são lixo:

modelo-agents-familia, modelo-agents-familia-0008, -0009, -0010, -0011, -0012, -0013, -0014,
-0016, -0017, -0018, -0021, -0022, -0023, -0024, -0025, -goncalves, -rafael.

## candidatos (lista de exclusão proposta — NADA foi apagado)

O "nunca rodou" de 37 se divide em três grupos bem diferentes:

1. **Pendentes por data (30) — NÃO excluir:** 18 `modelo-agents-*` (06:30Z de 17/12) e 12
   `rotina-*` do tipo `at` com data futura (17/12, 18/12, 21/12, 26/12 e jan/2027).
2. **Desligados e sem uso (7) — candidatos de verdade:**
   - `heartbeat-*` (5): familia, prospectai, familia-goncalves, main, familia-rafael — disabled,
     nunca rodaram, `every 30 min`.
   - `rotina-***` agenda 7h (2, disabled, nunca rodaram): ids `480a8e3e…` (OKA-0016) e
     `5162deb2…` (OKA-0013).
3. **Desligados com histórico (4) — decidir caso a caso:** `compras-18h` (último 01/12),
   `agenda-do-dia-7h` (último 29/11, skipped) e 2 `rotina-***` que terminaram em error em 01/12
   (`rotina-***` em OKA-0002 e OKA-0011).

Nomes completos das rotinas pessoais ficaram fora deste arquivo de propósito (regra do repo);
estão em `openclaw cron list --all`, que só roda no servidor.
