# Fonte: Pixoom · Orçamento de Receitas

> Ficha de fonte. Racional documentado a partir da aba "Sobre" e da aba "Parâmetros" dos exports de 02/12/2026 (`receitas-por-job-2026`, `receitas-por-job-2027`). Itens marcados `[a confirmar]` precisam de resposta de quem mantém o Pixoom.

## Identificação

| Campo | Valor |
|---|---|
| Sistema | Pixoom (consome Way-V e Omie) |
| Relatório | Orçamento de Receitas: previsto × realizado por proposta e job |
| Exports analisados | 2026 (gerado em 02/12/2026 16:10) e 2027 (02/12/2026 16:12), por "Grupo Soluto Admin" |
| Filtros da tela | Todas as áreas · Todos os tipos · a faturar somado no REAL |
| Abas | Painel, Parâmetros, Base, Em branco no Way-V, Sobre |

## Colunas e regras `[regra]`

| Coluna | Regra |
|---|---|
| PREV | O plano de receitas do ano. Só o job que é linha do plano tem PREV. |
| FATURADO / REAL | Notas de serviço do Omie pela data de emissão. O job de cada nota é lido do texto da OS; nota que cita vários jobs é dividida pelo valor de cada job. |
| Faturado sem job indicado | Nota sem job citado, ou com número que não é job, fica nessa linha da proposta (ou em "Faturado sem proposta"). |
| A FATURAR | Valor do job − faturado no ano, nunca negativo. Só para job aberto no ano, cobrável e não recusado. Aberto de jan a jun entra em **julho**; de jul a dez, em **dezembro**. |
| REAL com ⌛ | Com "Somar o a faturar no REAL?" = Sim, o REAL do mês leva o a faturar. |
| DIF | (REAL − PREV) ÷ PREV. Semestre e total comparam o REAL com o PREV dos meses que já têm REAL. |
| Farol | Verde a partir de −5% (acima do previsto também é verde); amarelo de −5% a −10%; vermelho abaixo de −10%. |
| TIPO | Vem só do campo Tipo do projeto no Way-V (projeto do Omie em que a nota está lançada). Tipo vazio ou nota sem projeto: "Em branco no Way-V". Nada é presumido. Há regras de "A conferir" para combinações ambíguas (ex.: Projeto e Recorrência juntos). |

## Números do export `[fato]` (carga de 02/12/2026)

| | 2026 | 2027 |
|---|---|---|
| PREV | **zero** (plano não carregado) | R$ 2,12 mi, sendo 78% recorrência |
| FATURADO | R$ 7,18 mi | — |
| A FATURAR | R$ 2,69 mi (713 jobs) | zero |
| Notas que citam job | 135 de 588 | — |

## Perguntas sobre o racional `[a confirmar]`

- [ ] Por que o a faturar de jobs abertos no 1º semestre vai para julho, e do 2º para dezembro? É convenção provisória ou regra de negócio?
- [ ] O PREV de 2027 vem das previsões/contratos do Omie? Por que o de 2026 está vazio?
- [ ] O que não foi faturado em 2026 deveria aparecer em 2027? Hoje o a faturar de 2027 é zero.
- [ ] "Cobrável e não recusado": quais campos do Way-V definem isso?
- [ ] 19 jobs sem data de abertura nem de aprovação ficaram fora do a faturar. Quais são?
