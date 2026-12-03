# Matriz risco × controle

> **Status: rascunho.** Primeiras linhas a partir dos achados de dezembro/2026. Validar dono e frequência com o financeiro e a operação.

| ID | Processo | Risco | Controle (atual ou proposto) | Tipo | Dono | Frequência | Evidência | Onde mora | Status |
|---|---|---|---|---|---|---|---|---|---|
| C-001 | Faturamento de jobs | Nota emitida sem vínculo ao job; o represado fica superestimado e a receita não é atribuída | OS gerada pela integração Way-V → Omie carregando o nº do job | Preventivo · automático | Financeiro | Contínuo | Log da integração | Pixoom (integração) | proposto |
| C-002 | Cadastro de projetos | Projeto sem Tipo no `OPE.001`; receita cai em "Em branco no Way-V" | Tipo obrigatório na criação do projeto | Preventivo · automático | `[preencher]` | Contínuo | Configuração do formulário | Way-V | proposto |
| C-003 | Jobs | Jobs de teste em produção distorcem o represado | Testes só na U.N. TESTES; revisão mensal e exclusão. 1ª execução: Ti excluiu os 33 jobs da U.N. TESTES em 03/12/2026 (`decisoes/docs/decisao-001-excluir-jobs-un-testes.md`) | Detectivo · manual | Tiago Oliveira | Mensal | Lista de jobs da U.N. TESTES antes e depois | Way-V | em execução |
| C-004 | Recorrência | Contrato vence sem renovação lançada; a previsão cai sem aviso | Alerta 90 dias antes do vencimento | Detectivo · automático | `[preencher]` | Mensal | Relatório de vencimentos | Omie / Pixoom | proposto |
| C-005 | Emissão de notas | Nota emitida fora do Omie e lançada só como título manual: sem OS, sem vínculo com job ou projeto (R$ 1,22 mi em 2026) | Toda NFS-e emitida pelo módulo de notas do Omie a partir de OS; título manual de receita de serviço só com justificativa | Preventivo · manual | Financeiro (Marcos) | Mensal | Relatório de títulos `MANR` em categoria `1.01.*` | Omie | proposto |
