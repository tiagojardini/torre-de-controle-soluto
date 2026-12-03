# Matriz risco × controle

> **Status: rascunho.** Primeiras linhas a partir dos achados de dezembro/2026. Validar dono e frequência com o financeiro e a operação.

| ID | Processo | Risco | Controle (atual ou proposto) | Tipo | Dono | Frequência | Evidência | Onde mora | Status |
|---|---|---|---|---|---|---|---|---|---|
| C-001 | Faturamento de jobs | Nota emitida sem vínculo ao job; o represado fica superestimado e a receita não é atribuída | OS gerada pela integração Way-V → Omie carregando o nº do job | Preventivo · automático | Financeiro | Contínuo | Log da integração | Pixoom (integração) | proposto |
| C-002 | Cadastro de projetos | Projeto sem Tipo no `OPE.001`; receita cai em "Em branco no Way-V" | Tipo obrigatório na criação do projeto | Preventivo · automático | `[preencher]` | Contínuo | Configuração do formulário | Way-V | proposto |
| C-003 | Jobs | Jobs de teste em produção distorcem o represado | Revisão mensal e exclusão/marcação de testes | Detectivo · manual | `[preencher]` | Mensal | Lista revisada | Way-V | proposto |
| C-004 | Recorrência | Contrato vence sem renovação lançada; a previsão cai sem aviso | Alerta 90 dias antes do vencimento | Detectivo · automático | `[preencher]` | Mensal | Relatório de vencimentos | Omie / Pixoom | proposto |
