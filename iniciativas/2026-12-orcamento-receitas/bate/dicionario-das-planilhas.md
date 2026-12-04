# Dicionário das planilhas do bate

> O que é cada coluna das planilhas do bate (EPD, LEG, QLD e Financeiro), de onde vem e como é calculada. O comentário de ajuda de cada cabeçalho no Excel sai daqui: é o texto da coluna "Comentário no Excel".
> Colunas cinzas vêm do sistema ou de regra da torre. Colunas amarelas são respostas da área ou do Financeiro.

## Fontes

| Sigla | Fonte |
|---|---|
| Pixoom | Extrato de Projeto e Orçamento de Receitas 2026/2027, exports de 02/12/2026 (cargas do Way-V às 09:30 e do Omie às 14:54 e 16:04). Ver `fontes/docs/2026-12-03-pixoom-*.md`. |
| Way-V | API só leitura em 04/12/2026: FIN.001 legado (`OLD_FIN.001`), FIN.001 novo e FIN.002 novo. |
| Omie | API só leitura em 03/12/2026: NFS-e, OS e contratos de serviço. Ver `fontes/conferencias/2026-12-03-pixoom-x-omie.md`. |
| Regra da torre | Cálculo documentado aqui. Script `bate/scripts/bate3.py` nos arquivos do projeto. |

## Aba Jobs

O represado que depende da área. Uma linha por job aprovado e cobrável, sem nota, com valor ainda não liberado no Way-V.

| Coluna | Tipo | Origem | Como é calculada | Comentário no Excel |
|---|---|---|---|---|
| Cliente | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Razão social. Nasce no Omie e vai para o Way-V. | Cliente do job, com o nome do cadastro no Omie. |
| Projeto | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº da proposta/projeto no Way-V (OPE.001). | Nº do projeto (proposta) no Way-V. |
| Job | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº do job na Central de Jobs (OPE.002). | Nº do job no Way-V (Central de Jobs). |
| Serviço | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Serviço da tabela de jobs (CAD.010). | Serviço contratado neste job. |
| Responsável | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026); ajustes do Ti em 04/12 | Responsável do job no Way-V. Jobs que estavam no nome do Ti ou sem responsável foram distribuídos por ele em 04/12. "(saiu do time)" marca quem não está mais na equipe. | Quem cuida deste job. Se for alguém que saiu do time, responda por ele. |
| Situação no Way-V | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Coluna Execução do Extrato (Concluído, Em andamento, Sem execução) ou aba Aguardando aprovação. Para os jobs que só o Orçamento cobra, vem da conferência Pixoom × Omie de 03/12. | Como o job estava no Way-V em 02/12. |
| Ano de abertura | sistema/regra | Regra da torre | Ano da data de aprovação/abertura; sem data, o sufixo do nº do job (.25 = 2025). | Ano em que o job foi aberto. Jobs de anos anteriores também entram no represado. |
| Aberto/aprovado em | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | "Aprovado em" no Extrato; "Abertura" para os jobs que só o Orçamento cobra. | Data em que o job foi aprovado (ou aberto). |
| Valor do job (R$) | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Valor do job na tabela de jobs do Way-V (lookup). | Valor total do job no Way-V. |
| Já liberado no Way-V (R$) | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.001 legado e novo | Soma das parcelas com "Aprovação para faturamento = Sim". As cópias criadas pela migração de 10/11 contam uma vez só (job + parcela + valor). | O que a área já liberou para faturar (FIN.001 aprovado). Essa parte já está com o Financeiro. |
| Não liberado (R$) | sistema/regra | Regra da torre | A faturar do Pixoom menos a parte do Financeiro. Parte do Financeiro = liberado − faturado, sem passar do a faturar. Faturado = valor do job − a faturar do Pixoom. | O que ainda depende da área: não foi liberado no Way-V e não tem nota no Omie. É isto que você confirma. |
| Pista do sistema | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) e conferência Pixoom × Omie de 03/12 | Situação no Omie e evidência (OS/NF) do Extrato. Para os jobs que só o Orçamento cobra: "nenhuma OS do cliente cita o job". | O que o sistema achou no Omie. Ex.: "nota no projeto sem o nº do job" pode querer dizer que já foi faturado. |
| Nota da torre | sistema/regra | Ti / torre, 04/12/2026 | Observação manual sobre o job. | Observação do Ti sobre este job. Leia antes de responder. |
| Marco de faturamento atingido? | resposta | Resposta da área · [fato] confirmado pela área | Define se o valor é represado (marco atingido) ou previsão. | Sim: a condição para cobrar já aconteceu (ex.: protocolo, publicação, entrega). Não: ainda não aconteceu. Previsto: ainda vai acontecer, então informe o mês. |
| Situação real | resposta | Resposta da área | Já faturado · Vai faturar · Não vai faturar · Não sei. | Já faturado: tem nota (informe o nº). Vai faturar: ainda vai cobrar. Não vai faturar: cancelado ou não cobrável (informe o motivo). |
| Nº da NF, se já faturado | resposta | Resposta da área | Usado para achar a nota no Omie. | Se já foi faturado, o número da nota fiscal. |
| Quanto vai faturar (R$) | resposta | Resposta da área · [promessa] | Vai na projeção em coluna própria. | Quanto deste job você ainda vai faturar. Se for o valor de "Não liberado", pode repetir. |
| Mês previsto | resposta | Resposta da área · [promessa] | Lista dez/26 a dez/27. | Mês em que você espera faturar. |
| Motivo | resposta | Resposta da área | Lista fechada. | Por que ainda não faturou ou por que não vai faturar. |
| Observação | resposta | Resposta da área | Texto livre. | Qualquer informação útil: PO, contato do cliente, erro de cadastro, combinado com o cliente. |

## Aba Resumo por projeto

Atalho para projetos com mais de 20 jobs.

| Coluna | Tipo | Origem | Como é calculada | Comentário no Excel |
|---|---|---|---|---|
| Projeto | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº da proposta/projeto no Way-V (OPE.001). | Nº do projeto (proposta) no Way-V. |
| Cliente | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Razão social. Nasce no Omie e vai para o Way-V. | Cliente do job, com o nome do cadastro no Omie. |
| Jobs | sistema/regra | Regra da torre | Nº de jobs do projeto nesta planilha. Só aparecem projetos com mais de 20 jobs. | Quantos jobs deste projeto estão na aba Jobs. |
| Não liberado (R$) | sistema/regra | Regra da torre | Soma do "Não liberado" dos jobs do projeto. | Total não liberado do projeto. |
| Tudo já faturado? | resposta | Resposta da área | Atalho para projetos grandes. | Se todos os jobs deste projeto já foram faturados, responda aqui e pule as linhas dele na aba Jobs. |
| Observação | resposta | Resposta da área | Texto livre. | Qualquer informação útil: PO, contato do cliente, erro de cadastro, combinado com o cliente. |

## Aba Pipeline de jobs

Pipeline de jobs (Carteira em aprovação): jobs que o cliente ainda não aprovou. Fora do represado.

| Coluna | Tipo | Origem | Como é calculada | Comentário no Excel |
|---|---|---|---|---|
| Cliente | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Razão social. Nasce no Omie e vai para o Way-V. | Cliente do job, com o nome do cadastro no Omie. |
| Projeto | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº da proposta/projeto no Way-V (OPE.001). | Nº do projeto (proposta) no Way-V. |
| Job | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº do job na Central de Jobs (OPE.002). | Nº do job no Way-V (Central de Jobs). |
| Serviço | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Serviço da tabela de jobs (CAD.010). | Serviço contratado neste job. |
| Responsável | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026); ajustes do Ti em 04/12 | Responsável do job no Way-V. Jobs que estavam no nome do Ti ou sem responsável foram distribuídos por ele em 04/12. "(saiu do time)" marca quem não está mais na equipe. | Quem cuida deste job. Se for alguém que saiu do time, responda por ele. |
| Cadastrado em | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026), aba Aguardando aprovação | Data de cadastro do job na Central de Jobs. | Quando o job foi cadastrado. |
| Dias desde o cadastro | sistema/regra | Regra da torre | 04/12/2026 menos a data de cadastro. | Há quantos dias o job espera a aprovação do cliente. |
| Valor do job (R$) | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Valor do job na tabela de jobs do Way-V (lookup). | Valor total do job no Way-V. |
| Nota do sistema | sistema/regra | Torre | Inconsistência encontrada no cruzamento Way-V × FIN.001. | Algo que não bate no sistema. Confira. |
| O cliente vai aprovar? | resposta | Resposta da área · [promessa] | Sim · Não · Não sei. | O cliente ainda vai aprovar este job? |
| Mês previsto de faturamento | resposta | Resposta da área · [promessa] | Entra na projeção de 2027 como promessa. | Se o cliente aprovar, em que mês você espera faturar. |
| Cancelar no Way-V? | resposta | Resposta da área | Se Sim, o job sai do pipeline (o Ti cancela). | Sim se o job não vai acontecer e deve ser cancelado no Way-V. |
| Observação | resposta | Resposta da área | Texto livre. | Qualquer informação útil: PO, contato do cliente, erro de cadastro, combinado com o cliente. |

## Aba Só para registro

Jobs cancelados, fora da conta. Só histórico.

| Coluna | Tipo | Origem | Como é calculada | Comentário no Excel |
|---|---|---|---|---|
| Cliente | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Razão social. Nasce no Omie e vai para o Way-V. | Cliente do job, com o nome do cadastro no Omie. |
| Projeto | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº da proposta/projeto no Way-V (OPE.001). | Nº do projeto (proposta) no Way-V. |
| Job | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº do job na Central de Jobs (OPE.002). | Nº do job no Way-V (Central de Jobs). |
| Serviço | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Serviço da tabela de jobs (CAD.010). | Serviço contratado neste job. |
| Situação no Way-V | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Coluna Execução do Extrato (Concluído, Em andamento, Sem execução) ou aba Aguardando aprovação. Para os jobs que só o Orçamento cobra, vem da conferência Pixoom × Omie de 03/12. | Como o job estava no Way-V em 02/12. |
| Aberto/aprovado em | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | "Aprovado em" no Extrato; "Abertura" para os jobs que só o Orçamento cobra. | Data em que o job foi aprovado (ou aberto). |
| Valor do job (R$) | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Valor do job na tabela de jobs do Way-V (lookup). | Valor total do job no Way-V. |
| Nota da torre | sistema/regra | Ti, 04/12/2026 | Job cancelado (Etapa operacional no Way-V). Fora da conta. | Job cancelado. Está aqui só para histórico; não entra na conta. |
| Observação | resposta | Resposta da área | Texto livre. | Qualquer informação útil: PO, contato do cliente, erro de cadastro, combinado com o cliente. |

## Aba Liberações paradas

Liberações (FIN.001) abertas e não aprovadas.

| Coluna | Tipo | Origem | Como é calculada | Comentário no Excel |
|---|---|---|---|---|
| Responsável | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.001 | Responsável (Assignee) do registro de liberação. | Quem está com esta liberação no Way-V. |
| Formulário | sistema/regra | Way-V, API só leitura, 04/12/2026 | FIN.001 legado (OLD_FIN.001) ou FIN.001 novo. | Em qual formulário de liberação está o registro. |
| Criada em | sistema/regra | Way-V, API só leitura, 04/12/2026 | Data de criação do registro. | Quando a liberação foi criada. |
| Projeto | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº da proposta/projeto no Way-V (OPE.001). | Nº do projeto (proposta) no Way-V. |
| Cliente | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.001 | Empresa Cliente do registro. | Cliente da liberação. |
| Job | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº do job na Central de Jobs (OPE.002). | Nº do job no Way-V (Central de Jobs). |
| Parcela | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.001 | Número da parcela / total de parcelas. | Qual parcela do job está parada. |
| Valor da parcela (R$) | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.001 | Valor da Parcela. | Valor desta parcela. |
| Situação no Way-V | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.001 | Em andamento, Aguardando aprovação ou Bloqueada. Só entram registros não aprovados e sem outra liberação aprovada da mesma parcela. | Situação do registro: ainda não foi aprovado para faturamento. |
| Condição de faturamento | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.001 | Campo "Observação / Condição de Faturamento" (texto livre). | Condição para faturar, como foi escrita na liberação. |
| O que fazer? | resposta | Resposta da área | Aprovar · Já foi faturado · Cancelar · Não sei. | Diga o que fazer com esta liberação. "Aprovar" quer dizer que pode faturar. |
| Mês previsto | resposta | Resposta da área · [promessa] | Lista dez/26 a dez/27. | Mês em que você espera faturar. |
| Observação | resposta | Resposta da área | Texto livre. | Qualquer informação útil: PO, contato do cliente, erro de cadastro, combinado com o cliente. |

## Aba Recorrência 2027

Contratos de recorrência ou mensalidade fixa sem previsão completa em 2027.

| Coluna | Tipo | Origem | Como é calculada | Comentário no Excel |
|---|---|---|---|---|
| Área | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Área do projeto no Pixoom (EPD, LEG, QLD, GET). | Área do contrato. |
| Cliente | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Razão social. Nasce no Omie e vai para o Way-V. | Cliente do job, com o nome do cadastro no Omie. |
| Proposta | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº da proposta no Orçamento de Receitas. | Nº da proposta do contrato. |
| Tipo | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026), campo Tipo do OPE.001 | Recorrência ou Projeto (mensalidade fixa). | Tipo do contrato no Way-V. |
| Situação | sistema/regra | Regra da torre (Orçamento 2026 × 2027) | Compara o faturado em 2026 com a previsão (PREV) de 2027: sem previsão, previsão que termina antes de dez/27, ou previsão menor que 2026. | Por que este contrato está aqui. |
| Último valor mensal (R$) | sistema/regra | Regra da torre | Último PREV mensal de 2027. Sem previsão, a mediana do faturado de set a nov/26. | Valor mensal de referência. |
| Meses sem previsão em 2027 | sistema/regra | Regra da torre | Meses de 2027 sem PREV no Pixoom. | Meses de 2027 que ainda não têm valor previsto no sistema. |
| Valor sugerido +7% (R$/mês) | sistema/regra | Regra da torre · estimativa | Último valor × 1,07. Só para Tipo = Recorrência. É estimativa até a área confirmar (glossário: Renovação provável). | Sugestão com 7% de reajuste. Se o valor for outro, informe ao lado. |
| Nota | sistema/regra | Omie, API só leitura, 03/12/2026 (contratos de serviço) e conferência Pixoom × Omie | Observação sobre o contrato no Omie. | O que o Omie mostra sobre este contrato. |
| Responsável (sugerido) | sistema/regra | Regra da torre | Quem tem mais jobs da proposta; senão, o gestor da área. | Quem deve conhecer este contrato. |
| Renova? | resposta | Resposta da área · [promessa] | Sim · Não · Talvez. | O contrato vai renovar em 2027? |
| Valor esperado (R$/mês), se diferente | resposta | Resposta da área · [promessa] | Substitui o +7% quando preenchido. | Se o valor mensal não for o sugerido, informe o valor esperado. |
| A partir de | resposta | Resposta da área · [promessa] | Mês de início do novo valor. | A partir de que mês vale o valor. |
| Observação | resposta | Resposta da área | Texto livre. | Qualquer informação útil: PO, contato do cliente, erro de cadastro, combinado com o cliente. |

## Aba Clientes 2027

Clientes de jobs: histórico de 2026 e o que a área espera para 2027.

| Coluna | Tipo | Origem | Como é calculada | Comentário no Excel |
|---|---|---|---|---|
| Área | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Área no Orçamento de Receitas. | Área do cliente. |
| Cliente | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Razão social. Nasce no Omie e vai para o Way-V. | Cliente do job, com o nome do cadastro no Omie. |
| Faturado jobs jan–nov/26 | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026), Orçamento 2026 (FATURADO, Tipo = Job); bate com o Omie (conferência de 03/12) | Soma das notas de jobs do cliente de janeiro a novembro de 2026. | Quanto o cliente faturou em jobs em 2026, até novembro. |
| Média mensal (11 meses) | sistema/regra | Regra da torre | Faturado jan–nov/26 ÷ 11. | Média por mês em 2026. |
| Previsto 2027 no Pixoom (jobs) | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026), Orçamento 2027 (PREV, Tipo = Job) | Previsão de jobs já lançada no Omie para 2027. | O que já está previsto no sistema para 2027. |
| Responsável (sugerido) | sistema/regra | Regra da torre | Quem tem mais jobs do cliente; senão, o gestor da área. | Quem deve conhecer este cliente. |
| Expectativa 2027 (R$) | resposta | Resposta da área · [promessa] | Vai na projeção como promessa, em coluna própria. | Quanto você espera faturar com este cliente em 2027, além do que já está previsto. |
| Nº de jobs esperado em 2027 | resposta | Resposta da área · [promessa] |  | Quantos jobs você espera do cliente em 2027. |
| Propostas que faltam lançar | resposta | Resposta da área | Nº das propostas fechadas que ainda não estão no sistema. | Propostas já fechadas que ainda não foram lançadas no Way-V/Omie. |
| Observação | resposta | Resposta da área | Texto livre. | Qualquer informação útil: PO, contato do cliente, erro de cadastro, combinado com o cliente. |

## Aba Liberado e sem nota

Planilha do Marcos. A operação liberou (FIN.001 aprovado) e não há nota que cite o job.

| Coluna | Tipo | Origem | Como é calculada | Comentário no Excel |
|---|---|---|---|---|
| Cliente | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Razão social. Nasce no Omie e vai para o Way-V. | Cliente do job, com o nome do cadastro no Omie. |
| Projeto | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº da proposta/projeto no Way-V (OPE.001). | Nº do projeto (proposta) no Way-V. |
| Job | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº do job na Central de Jobs (OPE.002). | Nº do job no Way-V (Central de Jobs). |
| Serviço | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Serviço da tabela de jobs (CAD.010). | Serviço contratado neste job. |
| Responsável | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026); ajustes do Ti em 04/12 | Responsável do job no Way-V. Jobs que estavam no nome do Ti ou sem responsável foram distribuídos por ele em 04/12. "(saiu do time)" marca quem não está mais na equipe. | Quem cuida deste job. Se for alguém que saiu do time, responda por ele. |
| Valor do job (R$) | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Valor do job na tabela de jobs do Way-V (lookup). | Valor total do job no Way-V. |
| Liberado no Way-V (R$) | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.001 legado e novo | Soma das parcelas aprovadas para faturamento (sem duplicatas da migração). | Quanto a operação já liberou para faturar. |
| Faturado segundo o Pixoom (R$) | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Valor do job − a faturar do Pixoom. | Quanto o Pixoom considera já faturado (nota que cita o job). |
| Liberado e sem nota (R$) | sistema/regra | Regra da torre | Liberado − faturado, sem passar do a faturar do Pixoom. | O que foi liberado e não tem nota com o nº do job. |
| Formulário | sistema/regra | Way-V, API só leitura, 04/12/2026 | Formulário da última liberação aprovada. | Onde está a liberação. |
| Liberado em | sistema/regra | Way-V, API só leitura, 04/12/2026 | Data da última atualização da liberação aprovada. | Quando foi liberado. |
| FIN.002 | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.002 | "Concluído" quando há cobrança FIN.002 concluída para o job. | Situação da cobrança (FIN.002) no Way-V. |
| OS no Omie | sistema/regra | Way-V, API só leitura, 04/12/2026, campo OS-Omie do FIN.002 | Nº da OS gerada no Omie pela integração. | OS do Omie ligada à cobrança. |
| Situação real | resposta | Resposta do Financeiro | Já faturado · Vai faturar · Não vai faturar · Não sei. | Já faturou? Vai faturar? Se não vai, por quê? |
| Nº da NF, se já faturado | resposta | Resposta do Financeiro |  | Nº da nota, se já faturado (muitas notas não citam o nº do job). |
| Mês previsto | resposta | Resposta da área · [promessa] | Lista dez/26 a dez/27. | Mês em que você espera faturar. |
| Motivo | resposta | Resposta do Financeiro | Lista fechada. | O que trava o faturamento. |
| Observação | resposta | Resposta da área | Texto livre. | Qualquer informação útil: PO, contato do cliente, erro de cadastro, combinado com o cliente. |

## Aba Já faturados (confirmar)

Planilha do Marcos. O Omie tem OS que cita o job e nota; confirmar para tirar do a faturar.

| Coluna | Tipo | Origem | Como é calculada | Comentário no Excel |
|---|---|---|---|---|
| Cliente | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Razão social. Nasce no Omie e vai para o Way-V. | Cliente do job, com o nome do cadastro no Omie. |
| Projeto | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº da proposta/projeto no Way-V (OPE.001). | Nº do projeto (proposta) no Way-V. |
| Job | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Nº do job na Central de Jobs (OPE.002). | Nº do job no Way-V (Central de Jobs). |
| Serviço | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Serviço da tabela de jobs (CAD.010). | Serviço contratado neste job. |
| Responsável | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026); ajustes do Ti em 04/12 | Responsável do job no Way-V. Jobs que estavam no nome do Ti ou sem responsável foram distribuídos por ele em 04/12. "(saiu do time)" marca quem não está mais na equipe. | Quem cuida deste job. Se for alguém que saiu do time, responda por ele. |
| Valor do job (R$) | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026) | Valor do job na tabela de jobs do Way-V (lookup). | Valor total do job no Way-V. |
| A faturar no Pixoom (R$) | sistema/regra | Pixoom, Extrato de Projeto e Orçamento de Receitas (exports de 02/12/2026), Orçamento 2026 | Valor que o Pixoom ainda considera a faturar. | Quanto o Pixoom ainda mostra como a faturar. |
| Nota encontrada no Omie | sistema/regra | Omie, API só leitura, 03/12/2026 | NFS-e encontrada pela OS que cita o job. | Nota que achamos no Omie para este job. |
| OS que citam o job | sistema/regra | Omie, API só leitura, 03/12/2026 | OS cujo texto cita o nº do job. | OS do Omie que citam o job. |
| Confirma que já foi faturado? | resposta | Resposta do Financeiro | Se Sim, o job sai do a faturar. | Confirme se a nota cobre este job. |
| Observação | resposta | Resposta da área | Texto livre. | Qualquer informação útil: PO, contato do cliente, erro de cadastro, combinado com o cliente. |

## Aba Concluído sem OS

Planilha do Marcos. Cobranças FIN.002 concluídas sem OS registrada.

| Coluna | Tipo | Origem | Como é calculada | Comentário no Excel |
|---|---|---|---|---|
| FIN.002 (fim do id) | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.002 | Últimos 6 caracteres do id do registro. | Identificação do registro FIN.002 no Way-V. |
| Criado em | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.002 |  |  |
| Projeto | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.002 |  |  |
| Cliente | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.002 |  |  |
| Jobs e parcelas | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.002, Tabela de Parcelas e Jobs |  |  |
| Valor (R$) | sistema/regra | Way-V, API só leitura, 04/12/2026, FIN.002 (nValUnit) |  |  |
| O que falta? | resposta | Resposta do Financeiro |  | A cobrança está concluída no Way-V mas não tem OS do Omie registrada. O que falta? |
| Mês previsto | resposta | Resposta da área · [promessa] | Lista dez/26 a dez/27. | Mês em que você espera faturar. |
| Observação | resposta | Resposta da área | Texto livre. | Qualquer informação útil: PO, contato do cliente, erro de cadastro, combinado com o cliente. |

---

*Gerado em 04/12/2026 a partir de `bate/scripts/ajuda.py`.*
