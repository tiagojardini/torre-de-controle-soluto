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
- Ficam fora desta exclusão 4 testes da Ávita/Adalvo que não estão na U.N. TESTES (A.0038.26, A.0039.26, A.0043.26, 0001.26). Eles continuam como achado em aberto.
- P9 (filtro no Pixoom) continua útil para testes futuros.

## Premissas e quando revisar
- Exclusão feita pelo Ti; confirmação pendente na próxima leitura do Way-V ou do Pixoom.
- Revisar em 05/01/2027, junto com o controle C-003.
