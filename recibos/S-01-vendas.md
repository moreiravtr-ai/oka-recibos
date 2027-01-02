# S-01-vendas

Gerado em 2027-01-01T21:40:29-03:00 na VPS (srv2225392).

```
S-01 — modo vendas no AGENTS das 20 casas: acolhe, explica, tira dúvida e manda para o site
VPS srv2225392 · 2027-01-02T00:45Z (01/01 21:45 BRT) · nada foi cobrado, nenhuma mensagem saiu

===== NOTA DE NUMERAÇÃO (antes de tudo) =====
  Já existe um recibo "S-01" neste repo, de 26/12/2026: o diagnóstico do canal que ficou mudo depois
  do restart. Este é outro trabalho, com o mesmo número. Não sobrescrevi aquele (recibos/S-01.md fica
  como está); este saiu como S-01-vendas. Se o número certo for outro, é só renomear o arquivo.

===== O QUE FOI ESCRITO (molde) =====
  modelo-familia/agents/vendas.md      863 caracteres (910 com os marcadores), seção nova
  modelo-familia/manifesto.json        seção "vendas" na posição 2, âncora <!-- modelo:boasvindas -->
                                       (backup manifesto.json.bak-20270102-s01-antes)

  A regra, como ficou no AGENTS de cada casa (verbatim, uma linha por item):
  · Número fora de todas as famílias é vendas, não cliente: acolha em 1 linha, diga em linguagem de casa
    o que o Oká faz (organiza a vida da família pelo WhatsApp) e pergunte o que ela quer resolver na casa.
  · Preços, os únicos que existem: Essencial R$ 39,90/mês, até 4 pessoas; Turbo R$ 89,90/mês, até 8,
    ilimitado no resto. Anual com 2 meses de economia; 7 dias grátis, sem cartão.
  · Dúvida com honestidade: é pelo WhatsApp, sem aplicativo; não emitimos nota fiscal. O que não souber,
    diga que não sabe — e não prometa prazo.
  · Depois de responder, convide em pergunta: "posso te mandar o link para criar a conta?"; se sim, mande
    https://meuoka.com.br/cadastro.
  · Proibido: inventar preço ou desconto, cobrar, pedir cartão ou PIX no chat, prometer ativação imediata,
    falar de bastidor. Cadastro e pagamento são no site.

  Preços conferidos contra a fonte que já existia (modelo-familia/scripts/familia_lib.py, P-01): Essencial
  R$ 39,90 com 4 pessoas e Turbo R$ 89,90 — iguais. O link de cadastro não existia em nenhum arquivo do
  workspace: entrou como o pedido manda.

===== A RÉGUA: ANTES → DEPOIS (caracteres do AGENTS.md, teto 50.000) =====
  medida com bin/aplicar-modelo.sh --todas --sim, e conferida no disco depois de aplicar:
    familia (Vitor)   48.394 → 49.889   ← MAIOR, margem de 111
    familia-0028      46.422 → 47.917
    familia-0021      46.335 → 47.830
    familia-0024/25/27 46.335 → 47.830
    familia-0018      46.079 → 47.574
    familia-0017/22/23 46.078 → 47.573
    familia-0008      43.665 → 45.160
    familia-0009/11   43.140 → 44.635
    familia-0010      43.053 → 44.548
    familia-0012/13/14/16 42.875 → 44.370
    familia-goncalves 40.899 → 42.394
    familia-rafael    40.770 → 42.265   ← menor
  20/20 com +1.495 caracteres: 583 são a seção linguagem do W-04 (já estava no molde, pendente desde
  01/01) e 912 são a seção vendas. NENHUMA casa chegou ao teto; 10 casas passaram da linha de aviso de
  47.500 (aviso, não bloqueio — o teto é 50.000). O bloco ficou IDÊNTICO nas 20 (sha256 3f4393e4d8f8,
  910 caracteres) e todas as 20 o puseram imediatamente antes de <!-- modelo:boasvindas -->.

===== A DISTRIBUIÇÃO =====
  bin/aplicar-modelo.sh --todas --confirmar --agora  → 20/20 "OK aplicado", rc=0, nenhum bloqueio.
  · 20 diffs em modelo-familia/diffs/modelo-<agente>.diff (564 linhas cada)
  · backup por casa em <ws>/backups/modelo-20270101-21NNNN/ (39 diretórios desta rodada)
  · nenhuma casa ficou com AGENTS pendente (dados/modelo-pendente/ vazio nas 20 — o 03:30 não tem o que
    instalar por cima)

  VEIO JUNTO (não há opção de aplicar só um arquivo, e isto estava pendente e medido): a seção
  linguagem do W-04 (+583) e os cinco scripts do manifesto — compras.sh, financas.sh, veiculo.sh,
  veiculo-caderno.sh e familia_lib.py — todos com o conteúdo do molde. A allowlist NÃO mudou: o ponto 8
  do verificador já dava 23/23 (24/24 na casa do Vitor) ANTES e continua igual depois.

===== CONFERÊNCIA (--conferir, só leitura, nas 20) =====
  ponto 8 · allowlist × manifesto: OK nas 20 (23/23; 24/24 em familia)
  resultados, iguais aos de antes de aplicar — nada novo quebrou:
    familia ............. 15 OK · 1 NÃO SE APLICA (é o dono do curinga) — pronto
    familia-0013 ........ 14 OK · 1 FALTA · 1 DIVERGE — a FALTA é a automação de agenda do Vitor (rotina
                          0013-vitor-agenda-7h) e o DIVERGE é plano site 'Essencial' × local 'teste': os
                          dois já existiam (N-94: a 0013 não tem cron nenhum)
    as outras 18 ....... 14 OK · 2 DIVERGE — trial vencido / liberado_ate do site (ex.: 0021 liberado_ate
                          2026-12-29 já vencido há 3,4 dias). Pré-existente: o mesmo 14/2 foi medido na
                          0021 ANTES de aplicar.

===== SESSÃO DE TESTE =====
  apagada: agent:familia:cloudapi:teste-e20-20261210-184924 (a do teste E-20, de 10/12; transcript
  arquivado em agents/familia/sessions/e0803994-….jsonl.deleted.2027-01-02T00-38-44.762Z).
  A do Vitor (agent:familia:cloudapi:5518996937573) NÃO foi tocada — segue lá, como o pedido manda.
  Sobrou uma candidata que NÃO apaguei: agent:familia-0008:cloudapi:5511900000000 (número 5511900000000,
  que não está em nenhuma familia.json). Parece de teste, mas o dono dela não está documentado em lugar
  nenhum — fica o registro, não a ação.

===== O LIMITE HONESTO (o que a regra ainda NÃO alcança) =====
  Hoje um número desconhecido NÃO chega a agente nenhum: o shim (/data/.local/bin/oka-cloudapi.py,
  tratar(), ~l.1898-1911) responde com dois textos fixos (TEXTO_DESCONHECIDO_1/2) e para no terceiro
  "não te reconheço". Esses dois textos mandam para "meuoka.com.br" e não falam de plano, preço, anual
  nem dos 7 dias. Quer dizer: a regra ficou pronta e distribuída, mas só entra em cena quando um
  desconhecido chegar ao AGENTS — roteando o desconhecido para um agente de vendas, ou trocando os dois
  textos do shim. Nenhum dos dois foi feito: o pedido era a regra no AGENTS, e shim é outra decisão.

===== NÃO TOCADO (com prova) =====
  · openclaw.json: mtime 2026-12-26 16:02, intacto. Chaves/credenciais: nem abertas.
  · bancos das casas: nenhum .db escrito (find -mmin 120 vazio); só os sidecars -wal/-shm e o
    caderno-versao.log, que o verificador toca ao abrir o caderno em modo leitura.
  · outras regras do AGENTS: nenhuma linha saiu; o diff é só adição das duas seções.
  · gateway e shim: não reiniciados, não editados.
  · nenhuma mensagem enviada a ninguém.

===== PLACAR =====
  molde: 1 seção nova (863 chars) + manifesto (1 seção, posição 2)       ok
  20/20 casas aplicadas · bloco idêntico · antes de boasvindas            ok
  maior AGENTS: 48.394 → 49.889 de 50.000 (margem 111)                   ok
  --conferir nas 20: ponto 8 OK, nenhuma falha nova                      ok
  sessão de teste apagada (a do Vitor intacta)                           ok
```
