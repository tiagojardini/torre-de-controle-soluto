---
id: decisao-001
titulo: "Excluir do Way-V os jobs de teste da U.N. TESTES"
status: aceita
decidido_por: "Tiago Oliveira (Ti)"
data: 2026-12-03
revisar_em: 2027-01-05
relacionado: [iniciativas/2026-12-orcamento-receitas, C-003]
---

# Decisão: excluir do Way-V os jobs de teste da U.N. TESTES

## Contexto
Os testes da integração Way-V → Omie ficaram registrados como jobs na U.N. **TESTES** do Way-V (formulário de jobs `68d2f8440c0dc4a739c61fa9`, U.N. `6902665a564936be0b6f9d9d`). Eram 33 jobs na leitura de 03/12/2026: 23 aprovados, 1 a fazer e 9 em andamento, com cerca de R$ 38 mil de "a faturar" nos painéis. O Pixoom levou esses jobs para o Orçamento de Receitas e para o Extrato de Projeto como se fossem receita real.

## Opções consideradas
1. **Excluir na origem (Way-V)**: o Pixoom deixa de mostrar os testes sem depender de filtro. Contra: some o registro dos testes.
2. **Filtrar a U.N. TESTES no Pixoom (P9)**: os registros ficam, mas o painel depende do filtro.

## Decisão
**Escolhida: 1.** O Ti exclui os jobs listados na U.N. TESTES (ação dele, manual, em 03/12/2026). Claude não escreve no Way-V. A lista dos jobs lidos fica nos arquivos do projeto, em `iniciativas/2026-12-orcamento-receitas/bate/wayv-un-testes-jobs-2026-12-03.json`, como evidência do que existia antes da exclusão.

## Consequências
- O próximo export do Pixoom deve vir sem esses 33 jobs. Conferir na próxima carga: nenhum job da lista em nenhum painel.
- O bate já tinha tirado esses jobs (`bate/2026-12-03-triagem.md`).
- Os jobs de teste estão na U.N. TESTES em mais de um formulário (leitura de 03/12/2026, só leitura). Para limpar tudo, excluir em cada um:
  - `OPE.002. Central de Abertura de Jobs (Soluto)`: os 33 jobs da lista do Ti.
  - `OPE.009. Gestão de jobs e demandas operacionais (Soluto)`: 6 desses mesmos jobs também têm registro aqui (0913.26, 0915.26, 0916.26, 0917.26, 0936.26, 0939.26).
  - `OPE.010. Gestão de jobs e demandas operacionais (Ávita)`: A.0038.26 e A.0039.26 (cliente Adalvo, R$ 1.234 cada).
  - `OPE.012. Central de Abertura de Jobs (Ávita)`: A.0043.26 (cliente Adalvo, R$ 1.234).
- **Executado em 03/12/2026 (fim da tarde, Ti):** excluídos A.0038.26 e A.0039.26 (OPE.010), A.0043.26 (OPE.012, foi para a lixeira do Way-V) e os 6 registros do OPE.009. Falta conferir no próximo export do Pixoom que nenhum deles aparece, e se registros na lixeira deixam de ser lidos pelo Pixoom.
- O job 0001.26 (Adalvo, serviço "dfvfdvvfd", R$ 1.000, aberto em 07/10/2026 segundo o Orçamento do Pixoom de 02/12/2026) não foi encontrado em nenhum dos cinco formulários de jobs em 03/12/2026. Hipótese: já foi excluído depois do export. Conferir no próximo export.
- **04/12/2026 (Ti):** o job 0826.26 (Adalvo, "Campanha até 2 lotes", R$ 48.606,05, no nome da Fernanda Bileki, QLD, aberto em 01/10/2026; aparecia em "A conferir" no Extrato de 02/12/2026) também é teste. Fora da U.N. TESTES. O Ti pediu a exclusão da lixeira do Way-V. Saiu do bate e dos arquivos validados. Conferir no próximo export.
- **04/12/2026, manhã (Ti):** também eram teste e foram bloqueados e excluídos no Way-V:
  - 0835.26 Sandoz "Venda de ativo", R$ 1 mi. A CEO confirmou que é teste.
  - 0068.26 Abbott, R$ 3.000.
  - 0070.26 Giordano, R$ 2.540, junto com o registro que ele gerou no `OPE.007`.
  - 0028.25 Abbott, R$ 1.000.
  Todos saíram do bate e estão marcados nos arquivos validados.
- **04/12/2026, tarde (Ti):** também eram teste e foram excluídos: a liberação Abbott 0011.25 (FIN.001 novo, parcela 1/3, R$ 100 mil, criada em 10/11/2026) e os FIN.001 de teste dos jobs 0844.26, 0845.26 e 0916.26.
- **0833.26 Sandoz, R$ 97.212:** não é Soluto. É job da Ávita Care que a Fernanda abriu para testar o fluxo da Ávita. O Ti excluiu o job e a parcela em Aprovações de Faturamento (id 282).
- Adalvo aparece como cliente em vários testes (A.0038.26, A.0039.26, A.0043.26, 0001.26, 0826.26). `[hipótese]` é o cliente usado para testar; vale checar outros jobs Adalvo antes do fechamento.
- P9 (filtro no Pixoom) continua útil para testes futuros.

## Premissas e quando revisar
- Exclusão feita pelo Ti; confirmação pendente na próxima leitura do Way-V ou do Pixoom.
- Revisar em 05/01/2027, junto com o controle C-003.
