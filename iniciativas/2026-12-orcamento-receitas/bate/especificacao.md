# Especificação do xlsx de bate com a operação

> Um arquivo por área (EPD, LEG, QLD, GET). Simples e objetivo: a pessoa só responde as colunas amarelas. O arquivo gerado fica em `raw/` (não versionado).

## Nome do arquivo

`bate-orcamento-receitas-<AREA>-AAAA-MM-DD.xlsx`

## Aba 1 · Jobs 2026 (represado)

Uma linha por job ainda não faturado, já triado (sem testes, sem itens resolvidos por casamento de valor).

| Coluna | Origem | Quem preenche |
|---|---|---|
| Cliente | Way-V | — |
| Projeto | Way-V | — |
| Job | Way-V | — |
| Serviço | Way-V | — |
| Responsável | Way-V | — |
| Execução | Way-V | — |
| Valor do job | Way-V | — |
| Já faturado | Omie | — |
| A faturar | Cálculo | — |
| **Vai faturar? (S/N)** | — | Responsável |
| **Quanto ainda vai faturar (R$)** | — | Responsável |
| **Mês previsto** (dez/26 ou mês de 2027) | — | Responsável |
| **Motivo** (lista: aguarda cliente · aguarda Anvisa/órgão · aguarda liberação interna · já faturado · cancelado · outro) | — | Responsável |
| Observação | — | Responsável |

## Aba 2 · Recorrência 2027

Um contrato por linha, só os que terminam em 2027 ou somem da previsão.

| Coluna | Quem preenche |
|---|---|
| Cliente · Proposta · Último valor mensal · Mês de término | Ti |
| Valor sugerido (+7%) · Meses completados | Ti |
| **Renova? (S/N/Talvez)** | Responsável |
| **Valor esperado, se diferente** | Responsável |
| **Observação** | Responsável |

## Aba 3 · Clientes 2027 (jobs)

| Coluna | Quem preenche |
|---|---|
| Cliente · Média mensal histórica · Previsto no Omie | Ti |
| **Expectativa 2027 (R$ ou nº de jobs)** | Responsável |
| **Propostas que faltam** (nº / descrição) | Responsável |

## Regras de formato

- Colunas de resposta em amarelo, com validação de dados (listas) onde couber.
- Linhas congeladas no cabeçalho; filtros ligados.
- Valores em R$, sem casas decimais.
- Uma aba "Como responder" com 5 linhas no máximo.
