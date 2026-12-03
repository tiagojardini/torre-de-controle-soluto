# Fonte: Pixoom · Extrato de Projeto (jobs pendentes de faturamento)

> Ficha de fonte. Racional documentado a partir dos cabeçalhos e rodapés do export `jobs-pendentes-de-faturamento-2026-12-02`.

## Identificação

| Campo | Valor |
|---|---|
| Sistema | Pixoom |
| Relatório | Extrato de Projeto · Jobs pendentes de faturamento |
| Gerado em | 02/12/2026 16:19, por "Grupo Soluto Admin" |
| Cargas | Jobs do Way-V às 09:30 · OS do Omie às 14:54 · notas do Omie às 16:04 (02/12/2026) |
| Filtros | Execução: concluído e em andamento · Área: todas · Responsável: todos · Cliente: todos · Aprovado há: qualquer tempo |
| Abas | Pendentes · A conferir · Aguardando aprovação |

> Cargas em horários diferentes no mesmo dia: uma nota emitida entre 14:54 e 16:04 pode aparecer sem a OS correspondente. Use corte D-1 na conferência.

## Regras `[regra]`

| Situação | Regra |
|---|---|
| Pendente de faturamento | Job aprovado e cobrável no Way-V que ainda não virou nota no Omie. A ligação é o nº do job escrito na OS. |
| Parte faturada | O valor que falta é aproximado (supõe parcelas iguais). |
| A conferir | Ligação ambígua. Fica **fora do total**. Motivos: nota no projeto após a aprovação sem o nº do job; nota de mesmo valor sem o nº do job; projeto com previsão de contrato no Omie; parte faturada sem saber quanto falta; parece teste; só OS aberta; valor fora do padrão; citado em OS de outro cliente; sem projeto no Omie. |
| Aguardando aprovação | À parte. Execução e "aprovado há" não se aplicam. |
| Não soma com | "Atrasos do mês" e o a faturar dos contratos: o mesmo dinheiro pode aparecer nas duas. |
| Fora do escopo | Jobs da Ávita ainda não entram. |

## Números do export `[fato]`

| Aba | Jobs | Projetos | Valor |
|---|---|---|---|
| Pendentes | 62 | 16 | R$ 107 mil |
| A conferir | 321 | 36 | R$ 1,86 mi (R$ 1,10 mi é um único projeto: 2026.2171) |
| Aguardando aprovação | 35 | 7 | R$ 168 mil |

## Diferença para o Orçamento de Receitas

O Orçamento de Receitas considera só **jobs abertos no ano**; o Extrato considera **aprovados a qualquer tempo**, mas só com execução concluída ou em andamento. Por isso os totais não batem (R$ 2,69 mi × R$ 2,13 mi somando as três abas). Ver conferência em `fontes/conferencias/`.

## De onde vem cada coluna `[hipótese]` até a etapa 1

| Coluna | Sistema de origem | Observação |
|---|---|---|
| Projeto (raiz), Job, Serviço, Área, Responsável | Way-V (`OPE.001` e formulário OP) | Responsável é o dono do job: é para quem vai o bate. |
| Cliente, CNPJ | Omie → Way-V | Razão social. |
| Aprovado em, Dias, Execução, Finalizado em | Way-V | Execução vem da linha de execução do job; "Sem execução" quando não há. |
| Valor do job, Parcelas | Way-V (tabela de jobs) | |
| A faturar | Cálculo do Pixoom | Supõe parcelas iguais quando há parte faturada. |
| Situação no Omie, Outros motivos, Evidência (OS/NF) | Omie (OS e NFS-e) cruzado com o Way-V | Usa mais pistas que o Orçamento (nota no projeto, mesmo valor, OS aberta). |
| Ver também Atrasos do mês | Pixoom | Outro painel; não somar. |

Ressalva: o filtro de execução do cabeçalho não se aplica à aba A conferir (37 jobs "Sem execução"). Ver `fontes/conferencias/2026-12-03-pixoom-consistencia-interna.md`.
