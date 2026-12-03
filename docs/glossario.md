# Glossário

> Linguagem de negócio, não de banco de dados. O dicionário de campos de cada relatório fica em `fontes/`.
> **Status:** Rascunho (proposto pelo Ti) · Em validação (em discussão com dono) · Aprovado (registrado em `decisoes/`).
> Um termo só é usado como premissa em análise quando está **Aprovado**.

---

## Previsto (ou Internalizado)
**Status:** Rascunho · **Dono:** `[preencher]`
**Definição:** Receita esperada que **já está lançada no Omie**, como contrato de serviço, previsão ou parcela programada.
**Fonte:** Omie. Aparece como PREV no painel Orçamento de Receitas do Pixoom.
**Não confundir com:** Promessa.
**A validar:** "Previsto" e "Internalizado" são sinônimos para a CEO?

## Promessa
**Status:** Rascunho · **Dono:** responsável operacional pelo cliente
**Definição:** Receita que **pode** acontecer segundo quem conhece o cliente, sem lançamento em sistema. Ex.: "esse cliente deve abrir uns 4 jobs no 1º semestre".
**Fonte:** bate com a operação. Sempre marcada `[promessa]`, com nome e data de quem estimou.
**Regra:** nunca soma com Previsto sem estar em coluna separada.

## Job
**Status:** Rascunho · **Dono:** Operação
**Definição:** Serviço pontual dentro de um projeto, registrado em formulário OP no Way-V, com valor vindo da tabela de jobs via lookup. Pode ter uma ou mais parcelas liberadas pela operação.

## Projeto
**Status:** Rascunho · **Dono:** Comercial / Operação
**Definição:** Registro no `OPE.001` do Way-V que nasce de uma proposta. O campo **Tipo** diz como ele gera receita: Projeto, Job, Recorrência (pode ter mais de um).

## Recorrência
**Status:** Rascunho · **Dono:** Financeiro
**Definição:** Receita mensal de contrato de serviço, faturada direto no Omie.

## Parcela
**Status:** Rascunho · **Dono:** Operação
**Definição:** Fração do valor do job liberada para faturamento conforme marcos operacionais.

## Represado
**Status:** Rascunho · **Dono:** `[preencher]`
**Definição proposta:** Valor de jobs aprovados (e cobráveis) que ainda não virou nota fiscal.
**A validar:** recorte de tempo (só jobs de 2026 ou qualquer ano?), inclusão de jobs "A fazer", "Aguardando aprovação" e sem execução.

## A faturar (Pixoom · Orçamento de Receitas)
**Status:** `[regra]` documentada pela fonte
**Definição:** Valor do job menos o já faturado no ano, nunca negativo. Só para job aberto no ano, cobrável e não recusado. Job aberto de janeiro a junho entra em julho; de julho a dezembro, em dezembro.
**Fonte:** aba Sobre do export do Pixoom. Ver `fontes/docs/2026-12-03-pixoom-orcamento-de-receitas.md`.

## Pendente de faturamento (Pixoom · Extrato de Projeto)
**Status:** `[regra]` documentada pela fonte
**Definição:** Job aprovado e cobrável no Way-V que ainda não virou nota no Omie, casado pelo número do job escrito na OS.

## A conferir (Pixoom · Extrato de Projeto)
**Status:** `[regra]` documentada pela fonte
**Definição:** Job em que a ligação com o Omie é ambígua (há nota no projeto sem o nº do job, nota de mesmo valor, OS só aberta, parece teste, valor fora do padrão...). Fica **fora do total** de pendentes.

## Renovação provável
**Status:** Rascunho · **Dono:** `[preencher]`
**Definição proposta:** Meses vazios de um contrato de recorrência que termina no ano, preenchidos com o último valor mensal + **7%** de reajuste e marcados como renovação provável até a confirmação do responsável.
**A validar:** os 7% valem também para projetos com mensalidade fixa (Tipo = Projeto)? A base é o último valor mensal?

## Média histórica
**Status:** Rascunho · **Dono:** `[preencher]`
**Definição proposta:** Faturamento mensal médio do cliente (ou do cliente × tipo) numa janela definida, calculado a partir das notas do Omie.
**A validar:** janela (12 meses? 2025+2026?).

## U.N. × Área
**Status:** Em validação
**U.N. (unidade de negócio):** empresa no Way-V (Soluto, Ávita, Grupo Soluto).
**Área:** EPD, LEG, QLD, GET, como aparecem nos relatórios do Pixoom.
**A validar:** quando a demanda diz "filtrar por U.N.", ela quer dizer área?

---

*Última atualização: 2026-12-03*
