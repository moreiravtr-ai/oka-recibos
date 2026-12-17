# Recibo F-01 — a foto do servidor

Gerado por `bin/foto-servidor.sh` (só leitura) em 2026-12-17T01:27:42+00:00. Regra do repo respeitada: sem telefone, sem nome de pessoa, sem token, sem caminho de chave — só OKA-00xx, arquivo e linha.

```text

== 1. SISTEMA ==
2026-12-17T01:27:42+00:00
 01:27:42 up 33 days, 18:14,  0 users,  load average: 8.96, 6.83, 5.33
               total        used        free      shared  buff/cache   available
Mem:           503Gi       328Gi       5.5Gi       1.4Gi       177Gi       174Gi
Swap:          7.0Ti        45Gi       6.9Ti
memory.max = 4294967296
memory.current = 4116934656
cgroup: 3.84 GiB de 4.00 GiB (96%)
  sendo: anon 2.45 GiB (não devolvível) + page cache 1.19 GiB (devolvível)
loadavg=8.96 6.83 5.33

== 2. GIT (.openclaw) ==
261ca77 M-16: o shim responde o texto fixo antes do agente
status --short: 1 linha(s)
tag mais recente: modelo-2026-12-16d
check-ignore agents: .gitignore:2:agents/ agents

== 3. FICHAS (carimbo de dados/modelo.json) ==
fichas: 18
  18  2026-12-16#461d419c
sem carimbo: nenhuma

== 4. AUTOMAÇÕES (cron list --all) ==
total 80 | enabled 69 | disabled 11
lastRunStatus: {'ok': 40, None: 37, 'skipped': 1, 'error': 2}
  agenda-do-dia-7h             main                 status=skipped  ultimo=423.4 h erros=0 enabled=False
  rotina-***                   familia-goncalves    status=error    ultimo=373.5 h erros=1 enabled=False
  rotina-***                   familia-0011         status=error    ultimo=375.4 h erros=1 enabled=False
nunca rodaram: 37 (18 são modelo-agents-familia)

== 5. MAPA DE TEMPLATES DO enviar.sh (agenda) E ENVIOS ==
  16:#       agenda   --dia hoje|amanha [--agendas todas|<agenda>] [--outlook] → agenda_dia | agenda_vazia
  61:TIPOS = {"lembrete", "rotina", "vencimento", "aviso", "resposta"}
  62:JUNTA = {"lembrete", "rotina", "vencimento"}
  261:    return "agenda_dia", {"1": rot, "2": fdia(d), "3": "\n".join(linhas)}
  307:    return "lembrete", {"1": "hoje", "2": tx}     # A-56: o lembrete passou a ter {{1}}=quando e {{2}}=texto
  444:    "agenda_dia":   "oka_agenda_lembrete",
  445:    "agenda_vazia": "oka_agenda_lembrete",
  451:    "lembrete":     "oka_agenda_lembrete",           # A-56 (08/12/2026): reserva fora da janela de 24 h
  701:            if "sim" not in flags: registrar("agenda_vazia", "suprimido_vazia")   # A-45: marca do silêncio
templates enviados na janela: {'oka_fixar_contato': 17}
templates de agenda (oka_agenda*): nenhum
status dos envios: {'ok': 17, 'suprimido_vazia': 16, 'sem_destino': 1}
  OKA-0001:  16 envio(s), último 16/12 21:00
  OKA-0002:   9 envio(s), último 16/12 15:40
  OKA-0003:   3 envio(s), último 16/12 15:40
  OKA-0008:   3 envio(s), último 16/12 15:39
  OKA-0009:   5 envio(s), último 16/12 15:39
  OKA-0010:   3 envio(s), último 16/12 15:39
  OKA-0011:   3 envio(s), último 16/12 15:39
  OKA-0012:   3 envio(s), último 16/12 15:39
  OKA-0013:   1 envio(s), último 16/12 15:39
  OKA-0014:   6 envio(s), último 16/12 15:39
  OKA-0016:   3 envio(s), último 16/12 15:39
  OKA-0017:   3 envio(s), último 16/12 15:39
  OKA-0018:   3 envio(s), último 16/12 15:39
  OKA-0021:   3 envio(s), último 16/12 15:39
  OKA-0022:   3 envio(s), último 16/12 15:40
  OKA-0023:   3 envio(s), último 16/12 15:40
  OKA-0024:   3 envio(s), último 16/12 15:40
  OKA-0025:   3 envio(s), último 16/12 15:40

== 6. TEXTO DO fixar-contato ==
  /data/.openclaw/modelo-familia/templates/fixar_contato.json:10:  {"tipo": "QUICK_REPLY", "texto": "Agora não"}
  /data/.openclaw/modelo-familia/templates/fixar_contato.json:18: "uso": "dica de fixar o contato, UMA vez por família (b

== 7. C160 — turnos que chamaram a ferramenta read ==
  familia-0014         msgs=26   toolCalls=8    msgs com read=3
  familia-0016         msgs=2    toolCalls=0    msgs com read=0
  familia-goncalves    msgs=31   toolCalls=9    msgs com read=2
  familia              msgs=40   toolCalls=13   msgs com read=2
TOTAL na janela: 99 msg(s) de assistente, 30 toolCall(s), 7 turno(s) chamaram read em 4 agente(s) ativo(s)
(contagem completa, não amostra: os agentes sem evento na janela nem abrem o banco)

== 8. EGRESSO ==
  https://meuoka.com.br -> code=000 time=15.002618s ip=
  https://project--e4bf2031-63a4-4ee9-953c-a0e24caaeac4.lovable.app -> code=403 time=0.038714s ip=185.41.148.2

== 9. SEGREDO NO HEAD (só arquivo e contagem) ==
  ANATOMIA-familia-2026-11-27.md:6
  CLAUDE.md:1
  bin/oka-meta-custo.sh:3
  bin/oka-verificacoes.py:6
  bin/oka-vigia.sh:1
  bin/testar-agente.py:7
  modelo-familia/admin/planilha-casa.py:1
  modelo-familia/scripts/agenda-google.sh:1
  modelo-familia/scripts/compras.sh:2
  modelo-familia/scripts/enviar.sh:3
  modelo-familia/scripts/enviar.sh.novo:2
  modelo-familia/scripts/evento-google.sh:1
  modelo-familia/scripts/financas-google.sh:1
  modelo-familia/tests/primeira-conversa-shim.sh:1
  tests/k38-claim.py:1
  tests/k38-trava.py:1
blocos de chave privada: 0
valores literais longos: 0

== 10. identity/ e u4sapi-device ==
identity/: existe, 1 arquivo(s): u4sapi-device.json 
nomes de arquivo com u4sapi-device no disco: 0 conteúdo(s)

== 11. RETOMADA ==
workspace-0026: não existe
arquivos com "retomada" no nome: 0
scripts que mencionam retomada: foto-servidor.sh oka-familia-nova.sh oka-reconciliar.sh rotina.sh 
crons com retomada: nenhum
```
