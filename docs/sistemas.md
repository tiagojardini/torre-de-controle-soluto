# Sistemas e integrações

> Quem é fonte de quê. Ao citar um número, cite o sistema e a data/hora da carga.

## Mapa

| Sistema | Para que serve | É fonte de |
|---|---|---|
| **Way-V** | Processos e projetos. SaaS do fornecedor (infra dele); a Soluto tem credenciais de API e banco. | Projetos (`OPE.001`, com o campo Tipo), jobs (formulários OP), tabela de jobs com valor, parcelas liberadas pela operação, formulários de faturamento (`FIN.001`, `FIN.002`) |
| **Omie** | ERP administrativo-financeiro. | Clientes, departamentos, contratos de serviço (recorrência), previsões, OS, NFS-e, contas a receber |
| **Pixoom** | Sistema interno (app.pixoom.com.br) que consome Way-V e Omie. | Painéis derivados: Orçamento de Receitas (previsto × realizado) e Extrato de Projeto (jobs pendentes de faturamento). **Não é fonte primária.** |
| **SharePoint** | Documentos. | Propostas oficiais (`matriz.comercial` › `PROPOSTAS`), controles internos e procedimentos `[preencher: caminhos]` |

## Origem dos cadastros

| Cadastro | Nasce em | Vai para |
|---|---|---|
| Cliente | Omie | Way-V |
| Departamento | Omie | Way-V |
| Projeto | Way-V | Omie |

Hoje sincronizados por scripts na VM do fornecedor Dorpa, com um painel de checagem.

## Fluxos de faturamento

- **Jobs e parcelas de projeto com condicional de faturamento** saem do Way-V (registro aprovado → OS no Omie).
- **Contratos recorrentes** são faturados direto no Omie (Contratos de Serviço). Não passam pelo Way-V.
- A integração Way-V → Omie está sendo refeita em três scripts (envio `FIN.001` → `FIN.002`, agrupamento, envio para faturamento). Os scripts de cadastro ficam até a próxima integração.

## Convenções

- Nº de projeto/proposta: `ANO.NNNN.VV` (ano + número + versão; às vezes sem versão). Existem registros de 2026 sem o ponto (ex.: `20262171`). `[achado: padronizar]`
- Job: `NNNN.AA` (ex.: `0918.26`). Os jobs da **Ávita Care** têm o prefixo `A.` (ex.: `A.0044.26` = job 0044 aberto em 2026). Os da Soluto não têm prefixo.

## Pontos de quebra conhecidos

- O Omie não guarda o job. A ligação nota ↔ job depende do número do job escrito no texto da OS. Em 2026, 453 de 588 notas não citavam job (export Pixoom de 02/12/2026).
- Jobs da Ávita ainda não entram no Extrato de Projeto do Pixoom. O controle de faturamento dos projetos da Ávita Care (Joci) não é gerido no Way-V: fica numa planilha da Joci (Ti, 04/12/2026).
- Automação do Way-V que não dispara: o job 0306.26 não gerou registro no `OPE.005` (Gestão de Cosméticos ANVISA) mesmo com as condições atendidas. Só gerou depois que o Ti salvou de novo, em 04/12/2026. `[achado]`
- Clientes que funcionam como recorrência (ex.: GE) geram jobs no `OPE.007` que são finalizados sem liberação para o `FIN.001` (job 0722.26). O job fica coberto pelo contrato, mas o Pixoom o conta como a faturar. `[achado]` Regra a definir: job de cliente em recorrência não entra no a faturar. Ti, 14/12/2026: a recorrência da GE é da **EPD**; na **LEG** alguns serviços da GE são por job (faturáveis) e outros por projeto (Natália, Teams, 14/12/2026). O 0722.26 é LEG: rever a exclusão de 04/12.
- Way-V: formulário com data em 2027 continua aparecendo como vencido, e há outros com o mesmo problema (Natália, antes de 14/12/2026). `[achado]` Pedir os registros para abrir chamado.
- Parte das notas de 2026 (R$ 1,22 mi: janeiro, abril, maio) foi emitida fora do Omie e existe só como título manual no contas a receber, sem OS (conferência de 03/12/2026).
- O nº do projeto no Omie nem sempre é o da proposta no Way-V (ex.: Cytiva 2024.0029 no Omie × 2025.1776 no Pixoom).

---

*Última atualização: 2026-12-03*
