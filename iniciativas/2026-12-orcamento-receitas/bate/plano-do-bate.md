# Plano do bate com a operação

> Etapa 5 do `plano.md`, adiantada. **Não depende da reunião com a Gisele.** O xlsx pergunta o que só a operação sabe; as respostas da CEO (`perguntas.md`) entram depois como filtro na consolidação. Formato de cada aba em `especificacao.md`.

## Por que dá para não esperar a CEO

| Pergunta pendente com a CEO | Como o bate se protege |
|---|---|
| Recorte do represado (só 2026 ou qualquer ano; entram A fazer e Aguardando?) | O xlsx leva **todos** os jobs abertos, com colunas Ano de abertura e Situação. A consolidação filtra. |
| Sandoz R$ 1 mi é receita? | Fora do xlsx. Uma pergunta direta à responsável (Jocilaine), não à área. |
| 7% só para Recorrência? | O xlsx mostra o valor sugerido +7% só para Recorrência e pergunta "Renova? / Valor esperado" para Recorrência **e** Projeto mensal. |
| Janela da média histórica | A aba 3 mostra o faturado 2026 por cliente (fato). A média com outra janela entra depois, sem mudar a pergunta. |
| U.N. ou área | Um arquivo por área (EPD, LEG, QLD, GET), como o Ti anotou ("filtrar por área"). |

## O que entra

| Aba | Itens | De onde | Volume aproximado |
|---|---|---|---|
| 1 · Jobs (represado) | Pendentes + A conferir + Aguardando aprovação do Extrato, mais os 154 jobs que só o Orçamento cobra | Extrato e Orçamento de 02/12/2026, depois da triagem | ~550 jobs antes da triagem |
| 2 · Recorrência e projetos mensais 2027 | 18 linhas de PREV que terminam antes de dez/27, 2 recorrências sem PREV 2027 (STERIS 2025.1671, Sandoz 2023.0271), 12 projetos que faturaram em nov/26 sem PREV 2027, Roche 2025.1950 (queda) | Orçamento 2026 × 2027 | ~33 linhas |
| 3 · Clientes 2027 (jobs) | Clientes com job em 2026 | Orçamento 2026 | `[contar após triagem]` |

Sai antes de enviar (triagem, etapa 4): testes (2018.0033 e "TESTE SERVIÇO"), Sandoz 2026.2171, jobs que casam com nota de mesmo valor e data, códigos que não são job (`2026`, `6761`...).

## Quem recebe `[fato]` (Extrato, antes da triagem)

| Área | Responsáveis com jobs | Jobs | A faturar |
|---|---|---|---|
| EPD | Grasiele Gonçalves, Brenda Mendoza, Giovanna Oliveira, Jessica Todesquini, Mirella Andrade, Akiza Amorim, Giovana Ravagnani, Giovana Festuccia, Tiago Oliveira (testes), Sem responsável | 377 | R$ 806 mil |
| LEG | Beatriz Mendes, Julia Maria Gomes, Petra Ferronato, Vitor Gomes dos Santos, Natália Correa, Thales Correa | 29 | R$ 125 mil |
| QLD | Jocilaine Carvalho de Araujo (Sandoz), Paula Sousa, Fernanda Bileki, Amanda Silva Souza | 11 | R$ 1,20 mi (R$ 1,10 mi é Sandoz) |
| GET | — | 0 | — |

Os 154 jobs que só o Orçamento cobra não trazem responsável. O responsável sai do Way-V (formulário OP) na geração.

EPD concentra 90% das linhas. Para não afogar ninguém, projetos com mais de 20 jobs (Sephora 2024.0020, Abbott/St. Jude 2025.1940, STERIS 2021.0119, GE 2018.0033) ganham **uma linha de resumo por projeto** no topo ("Tudo faturado? S/N/Parte"), e só se a resposta for "Parte" a pessoa desce aos jobs.

## Perguntas fechadas (aba 1)

1. **Situação real** (lista): já faturado · vai faturar · não vai faturar (cancelado/cortesia) · não sei.
2. Se já faturado: **nº da NF** (texto curto). Isso resolve os 154 jobs e o "A conferir" sem precisar de nós.
3. Se vai faturar: **quanto** (R$) e **mês** (dez/26, jan/27 ... dez/27).
4. **Motivo** de não ter faturado (lista): aguarda cliente · aguarda Anvisa/órgão · aguarda liberação interna · aguarda parcela/marco · cancelado · outro.

As respostas entram como `[promessa]`, com nome e data de quem respondeu. Nunca somam com o PREV na mesma coluna.

## Calendário proposto

| Quando | O quê | Quem |
|---|---|---|
| até sex 04/12 | Triagem (etapa 4) e responsáveis do Way-V | Claude |
| seg 07/12 | Ti revisa um xlsx de amostra (EPD) e aprova o formato | Ti |
| seg 07/12 | Envio dos 3 arquivos por área | Ti |
| qui 10/12 | Lembrete a quem não respondeu | Ti |
| sex 11/12 | Prazo de resposta | Operação |
| seg 14/12 | Consolidação: represado real, mês previsto, previsão 2027 por fonte (Previsto · Renovação provável · Promessa) | Claude |

A pressa vem do faturamento de dezembro: o que "vai faturar em dez/26" precisa chegar ao Marcos antes do fechamento.

## O que confirmar com o Ti antes de gerar os xlsx finais
- Um arquivo por **área** (com filtro por responsável) ou um por **responsável**? Recomendação: por área, como anotado na reunião.
- Os 154 jobs que só o Orçamento cobra entram no bate (recomendado) ou esperam a resposta de quem mantém o Pixoom?
- Quem envia: o Ti, ou a Fernanda como revisora do fluxo?
