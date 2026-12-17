# Recibo F-06 — a troca do template nas 18 e a v2 pronta para a Meta

Executado em 2026-12-17T02:04Z–02:07Z (16/12 23:04–23:07 BRT). Modo manual, backup por família,
sem reinício e **sem nenhuma mensagem a família**. Sem telefone, nome de pessoa, token ou caminho
de chave.

## 1. `--todas --sim`: só o template mesmo

18 famílias conferidas uma a uma. Em **todas** as 17 que estavam em 461d419c a lista foi
exatamente a mesma:

- `templates/fixar_contato.json alterado`
- `AGENTS.md sem mudança` (caracteres iguais dos dois lados, em todas)
- `regra N-31 TRAVA: templates/fixar_contato.json (alterado)`

A 0021 já estava em 88040e75 e não tinha nada a fazer. **Nada além do template apareceu** — a
condição do bloco estava satisfeita, então segui.

## 2. Aplicação nas 17 (mais a 0021, que voltou a ser selada)

`bin/aplicar-modelo.sh --todas --confirmar --agora` — rc 0, 18 de 18 `OK aplicado`, nenhuma
recusa, nenhum bloqueio. Backup automático por família em `<workspace>/backups/modelo-20261216-2304xx`.

Carimbo depois:

| carimbo | famílias |
|---|---|
| **2026-12-16#88040e75** | **18 de 18** |

Botão secundário do template conferido no disco de cada uma: `Sair` em 18 de 18.

## 3. Os jobs `modelo-agents-*` das 03:30

Estão todos vivos (18, enabled, próxima execução 17/12 06:30Z), mas **ficaram órfãos**: não existe
`dados/modelo-pendente/` em nenhum workspace, porque o `--agora` instalou o AGENTS na hora. Quando
rodarem, o `--instalar-pendente` não terá o que instalar — execução vazia. Não apaguei nenhum:
isso é decisão sua.

## 4. A v2

`modelo-familia/templates/fixar_contato_v2.json` — cópia fiel da v1 com `nome_meta` =
`fixar_contato_v2` (o nome na Meta sai como **oka_fixar_contato_v2**), o botão secundário `Sair` e
o campo `uso` explicando que **o META_MAPA do enviar.sh ainda não aponta para ela** — sem essa
linha a v2 sai como texto livre e ninguém a usa. Não toquei no META_MAPA.

Validação com o render local de verdade (`--rascunho` num diretório descartável + `enviar.sh
--formato meta --sim`, nada enviado):

```
"template": "fixar_contato_v2", "idioma": "pt_BR",
"variaveis": ["Teste"],
"texto_final": "Olá, Teste, sabia que fixar o Oká ... responda SAIR."
```

O campo `botoes` do payload sai vazio (o enviar.sh lê outra chave) — e está certo assim: os botões
que a família vê são os da cópia aprovada na Meta, não os do JSON local. É a mesma razão do F-02.

## 5. Efeito no molde

Com a v2 no molde, o carimbo do modelo passou a **2026-12-16#929a0956**. Conferi na 0012: a única
mudança virou `templates/fixar_contato_v2.json novo` e o N-31 diz **"aplicaria sozinho"** — ou
seja, a fase 1 das 03:30 pode distribuir a v2 sem pedir mão humana, que era o objetivo.

## Para colar no WhatsApp Manager

- **Nome:** oka_fixar_contato_v2
- **Categoria:** MARKETING · **Idioma:** pt_BR
- **Corpo (texto fixo, com a variável):**

```
Olá, {{1}}, sabia que fixar o Oká nas conversas do WhatsApp te deixa mais produtivo? Isso te ajuda a registrar facilmente seus afazeres, compromissos e lembretes, sem precisar procurar o contato do Oká. Quer que eu te mande o passo a passo? Para não receber mais dicas como esta, responda SAIR.
```

- **Variáveis:** {{1}} = primeiro nome · exemplo "Maria"
- **Rodapé:** Oká · assistente de família no WhatsApp
- **Botões (resposta rápida), nesta ordem:**
  1. `Quero o passo a passo`
  2. `Sair`
