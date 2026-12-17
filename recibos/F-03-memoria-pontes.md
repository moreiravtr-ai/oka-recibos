# Recibo F-03 — memória e pontes: onde está o aperto

Leitura feita em 2026-12-17T01:44Z (16/12 22:44 BRT) com o gateway pid 221. Regra do repo: sem
telefone, nome de pessoa, token ou caminho de chave.

## 1. Memória agora

- cgroup: `memory.current` 3,70 GiB de 4,00 GiB (93%) — mas 1,09 GiB disso é page cache.
- anon (a régua do K-80): **2,42 GiB = 61%** do teto; limiar de alarme é 95% (3,80 GiB).
- RSS do gateway: **2,21 GiB = 55%** do teto; aviso em 70% (2,80 GiB), crítico em 80% (3,20 GiB).
- swap do cgroup: `memory.swap.max` 4,00 GiB, `memory.swap.current` **0** (nada foi para swap).

Conclusão do item: o "96%" da F-01 é o `memory.current`, que soma cache devolvível. Pelas duas
réguas que o vigia usa (anon e RSS), o servidor está a 61% e 55% — folga, sem alarme devido.

## 2. Alarme

- `dados/vigia.log`: 42 linhas, de 16/12 17:42Z a 17/12 01:30Z — e **zero** linhas com `mem:`
  (esse log só registra a ponte). Portanto: 0 ocorrências de `mem:conteiner:teto` e 0 de
  `mem:rss:critico` nas últimas 24 h.
- O último achado de memória está em `dados/vigia-estado.json`: `mem:conteiner:teto`
  ("contêiner em 3,99 GiB de 4,00 GiB (100%)"), primeira e última em **15/12 00:30Z**,
  resolvido em 15/12 00:45Z — há ~49 h, com 15 min de duração.
- O vigia rodou há 14 min (última execução 17/12 01:30:00, próxima 01:45:00), status ok.

## 3. Pontes (env do gateway, pid 221)

- `OKA_TELEMETRY_URL` → .../api/public/telemetry
- `OKA_CONFIG_URL` → .../api/public/family-config
- `OKA_SUMMARY_URL` → .../api/public/family-summary
- `OKA_FEEDBACK_URL` → .../api/public/feedback

As quatro apontam para `project--e4bf2031-….lovable.app`, **nenhuma** para `meuoka.com.br` — o
gateway em execução não depende do domínio que a F-01 viu em timeout. O 403 da F-01 foi um GET
sem corpo do curl; a checagem real do vigia usa o caminho com credencial e devolve **401 em
0,05 s** (host vivo, falhas seguidas = 0).

## 4. Telemetria

- Últimas três linhas (hora BRT, cadência de 10 min): 16/12 22:15:43, 22:25:42 e 22:35:42 —
  todas **HTTP 200 ok**.
- `telemetria-estado.json` da família amostrada: `crons_ts` = **2026-12-16T22:35:42-03:00**,
  `canal` = ok ("shim ok · túnel de pé"), `dias` com 2026-12-16 presente.
- Subiu **hoje** (16/12 BRT), às **22:35:42**, há ~8 min do momento da leitura.
- 17 famílias com pasta em `telemetria/`.

## 5. O que isso quer dizer

O aperto da F-01 não é memória de verdade: é cache. O que está de fato no fallback é a **ponte**:
as quatro URLs do gateway seguem no `lovable.app`, e o `meuoka.com.br` (domínio próprio) continua
fora de alcance — funciona, mas por baixo. As pontes respondem, a telemetria sobe e o vigia está
vivo; o que não existe é alarme de memória pendente.
