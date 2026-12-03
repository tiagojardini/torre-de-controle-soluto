# Cadeia da receita

> O caminho do dinheiro, do que foi vendido ao que foi recebido. Cada elo tem um sistema, uma chave de ligação e um ponto onde pode quebrar. A maior parte dos indicadores da torre mede a passagem entre dois elos.

## Projetos e jobs

```
Proposta ──► Projeto ──► Job ──► Parcela liberada ──► OS ──► NFS-e ──► Recebimento
SharePoint   Way-V       Way-V    Way-V (operação)     Omie   Omie      Omie
             OPE.001     form OP
```

| Elo | Sistema | Chave | O que pode quebrar |
|---|---|---|---|
| Proposta → Projeto | SharePoint → Way-V | Nº `ANO.NNNN.VV` | Proposta fechada sem projeto; Tipo do projeto em branco |
| Projeto → Job | Way-V | Lookup na tabela de jobs (valor) | Job sem valor, valor fora do padrão, job de teste |
| Job → Parcela | Way-V | Liberação operacional | Execução concluída sem parcela liberada (**represado**) |
| Parcela → OS | Way-V → Omie | Nº do job no texto da OS | OS sem o nº do job; job citado em OS de outro cliente |
| OS → Nota | Omie | OS | OS aberta sem nota |
| Nota → Recebimento | Omie | Título a receber | Inadimplência `[fora do escopo inicial]` |

## Recorrência

```
Proposta ──► Projeto (Tipo = Recorrência) ──► Contrato de serviço ──► NFS-e mensal ──► Recebimento
SharePoint   Way-V                            Omie                    Omie
```

| Elo | O que pode quebrar |
|---|---|
| Contrato → Previsão | Contrato termina sem renovação lançada (meses futuros vazios) |
| Previsão → Nota | Valor reajustado e não atualizado no contrato |

## Onde os indicadores se apoiam

- **Represado** = entre "Job aprovado/executado" e "Nota emitida".
- **Previsto × realizado** = entre "Previsão no Omie" e "Nota emitida".
- **Qualidade do vínculo** = % de notas que citam o job/projeto.

---

*Última atualização: 2026-12-03*
