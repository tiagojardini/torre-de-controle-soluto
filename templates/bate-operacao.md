# Template: Especificação do xlsx de bate com a operação

**Quando usar:** pedir à operação que confirme, corrija ou estime itens de uma iniciativa.
**Nome:** `iniciativas/<id>/bate/especificacao.md`. O xlsx gerado fica em `raw/` (não versionado).

---

# Bate com a operação — [iniciativa]

## Arquivo
`bate-<iniciativa>-<AREA>-AAAA-MM-DD.xlsx`, um por área.

## Aba [n] · [assunto]
Uma linha por [item], já triado (sem testes, sem itens resolvidos na conferência).

| Coluna | Origem | Quem preenche |
|---|---|---|
| [identificação do item] | [sistema] | — |
| [valores de referência] | [sistema / cálculo] | — |
| **[pergunta fechada: S/N]** | — | Responsável |
| **[valor ou mês]** | — | Responsável |
| **Motivo** (lista fechada) | — | Responsável |
| Observação | — | Responsável |

## Regras de formato
- Colunas de resposta em amarelo, com validação de dados (listas) onde couber.
- Cabeçalho congelado e filtros ligados.
- Uma aba "Como responder" com no máximo 5 linhas.
- Respostas entram como `[promessa]`, com nome e data de quem respondeu.
