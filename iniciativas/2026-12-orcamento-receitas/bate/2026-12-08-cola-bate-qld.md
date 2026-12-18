# Cola do Ti: bate de QLD com a Paula Sousa

> Uma página, só para o Ti. A Paula preenche a planilha que recebeu por e-mail (`bate-qld-2026-12-07.xlsx`), com a tela compartilhada; o Ti pergunta. Pergunte por PO, proposta e e-mail, nunca pelo nº da NF. Tudo o que ela disser é `[promessa]`, com nome e data.
> Fontes: Pixoom de 02/12/2026 (Orçamento de Receitas 2026 e 2027), Way-V de 04/12, OS do Omie lidas por API em 08/12/2026 (só leitura).

**QLD é pequena:** 3 jobs (R$ 44 mil não liberados), 5 linhas de recorrência, 5 clientes. Não tem liberações paradas nem Pipeline de jobs. Cabe em 30 minutos.

## Abertura (2 min)
"Antes da planilha: tem algum contrato que você sabe que vai renovar, mudar de valor ou acabar? Alguma proposta de recorrência fechada que ainda não começou a faturar?"

## Por projeto, do maior para o menor

| # | Projeto | Aba | Em jogo | Pergunta |
|---|---|---|---|---|
| 1 | **STERIS 2025.1671** (contrato 2022.0070.04, 6º aditivo) | Recorrência 2027 | R$ 28.600/mês; R$ 343 mil no ano | O contrato venceu em 30/11 e não tem nada em 2027. Renova? Por quanto (+7% = R$ 30.602)? A partir de quando? |
| 2 | **Roche 2025.1950** | Recorrência 2027 | R$ 16.500/mês de diferença; R$ 198 mil no ano | Em 2026 faturou R$ 30.250/mês; o Omie prevê R$ 13.750/mês em 2027. Qual o valor certo? A última nota cita o PO P001967845. |
| 3 | **Roche 2026.2041, job 0733.26** (auditoria) | Jobs | R$ 13.700 | A auditoria já aconteceu? Tem PO? Em que mês fatura? (As auditorias 0338 a 0340 foram no PO P001842462.) |
| 4 | **Terumo 20262159** | Recorrência 2027 | R$ 10.250/mês; R$ 123 mil no ano | Faturou nov/26 e nada em 2027. Continua? Por quanto e até quando? |
| 5 | **Penumbra 2020.0062** | Recorrência 2027 | R$ 15.500/mês, ago a dez/27 | A previsão acaba em jul/27. Renova? |
| 6 | **GCA Esthetics 2025.1682** | Recorrência 2027 | R$ 11.600/mês, out a dez/27 | A previsão acaba em set/27. Renova? |
| 7 | **JOTEC 2025.0134, job 0859.26** (inspeção Anvisa) | Jobs | R$ 30.000 | Já foi cobrado? Tem PO? `[hipótese]` Ainda não: o Pixoom achou o 0859 numa nota da Sephora que cita "jobs 0845 a 0873.26" (faixa de outro cliente). Nenhuma nota da JOTEC depois de abril. |
| 8 | **Memphis 2026.2001, job 0196.26** (hora avulsa) | Jobs | R$ 430 | O resto das horas vai ser cobrado ou fica assim? |

Depois, **Clientes 2027** (JOTEC, Roche, PTC, Align, CMR): quanto espera faturar em jobs com cada um em 2027.

## Recorrências de QLD e a pergunta da Paula

A pergunta dela: "proposta de recorrência já fechada que não está aparecendo, preciso incluir? Ou só não está lá porque já tem previsão para todos os meses de 2027?" **As duas coisas acontecem.** A aba só traz contratos com buraco em 2027 (bate3.py / bate_common.py). A previsão vem do **Omie** (contrato de serviço), não do Way-V.

| Recorrência QLD | Na planilha? | Por quê `[regra]` |
|---|---|---|
| STERIS, Roche, Terumo, Penumbra, GCA 2025.1682 | Sim | Têm meses sem previsão ou valor menor em 2027 |
| Cytiva 2025.1776 (R$ 49.965/mês) | Não | Previsão no Omie para os 12 meses de 2027. Nada a fazer |
| GCA Esthetics 2025.1701 (R$ 38.805/mês) | Não | Idem |
| **Neodent 2025.1882** | Não | Faturou fev a mai/26 (R$ 108 mil) e não tem previsão. **Perguntar:** volta em 2027? |
| **GCA Esthetics 2025.1684** | Não | Avulsa em 2026 (R$ 18 mil). **Perguntar:** tem algo em 2027? |
| Proposta fechada que nunca faturou | Não | Não está no Omie, por isso não aparece. **Ela inclui.** |

**Onde ela registra a proposta que falta (e Neodent ou GCA 2025.1684, se voltarem):** aba **Recorrência 2027**, **numa linha nova no fim** (linha 7 em diante). Preencha Cliente, Proposta, Tipo = Recorrência, Situação = "Proposta fechada, sem contrato no Omie", Renova? = Sim, Valor esperado (R$/mês), A partir de, e na Observação o mês em que fechou. Na linha nova a lista de opções não aparece: é só digitar.

**Proposta que ainda não fechou, mas com boa chance** (2ª pergunta da Paula, 08/12): **não entra no bate.** É negociação, `[promessa]`, e fica em conta separada (decisão de 06/12). Vai na planilha de negociações do COM.006 de QLD (`negociacoes-com006-qld-2026-12-06.xlsx`), com 8 propostas abertas: PTC 20262035 (R$ 40 mil no Way-V), STERIS 20262224, St Jude 20262157, Abbott 20261978, Anabion 20262166, Cosnova 20262214, Medison 20262203 e Synergy 20262151. Se a dela não estiver na lista, linha nova lá.

## Fechamento (3 min)
O que ficou "não sei" vai para a coluna Observação, com quem confirma. Ela devolve o arquivo por e-mail até sex 11/12. Contrato novo ou renovado vai para o Marcos lançar no Omie (a torre não escreve no Omie).
