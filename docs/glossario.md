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
**Status:** Em validação (definição aceita pelo Ti em 04/12/2026; ver `decisoes/docs/decisao-002-represado-e-projecao.md`) · **Dono:** Ti
**Definição:** Valor de job aprovado e cobrável **cujo marco de faturamento já foi atingido** e que ainda não tem nota no Omie. Vale para job aberto em **qualquer ano** (o ciclo de um serviço regulatório pode ser longo).
**Divide-se em:**
- **Represado na operação:** marco atingido, parcela não liberada no Way-V (sem `FIN.001` aprovado). Responde a área.
- **Represado no Financeiro:** `FIN.001` aprovado, sem nota. Responde o Marcos.
**Marco atingido, como saber:** o Way-V não guarda o marco como campo (a condição é texto livre em "Observação / Condição de Faturamento"). Sinais no sistema: execução concluída (Data de Finalização), "Data de expectativa para faturamento" vencida, ou parcela enviada ao Financeiro. Sem esses sinais, quem confirma é o responsável do job, no bate.
**Fica fora:** job "Aguardando aprovação" (Pipeline de jobs; decidido pelo Ti em 04/12/2026), job em andamento sem marco atingido (previsão) e job com nota emitida.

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

## Aguardando aprovação (job)
**Status:** Em validação (definido pelo Ti em 04/12/2026) · **Dono:** Operação
**Definição:** Job cadastrado na Central de Jobs (`OPE.002`) que o **cliente ainda não aprovou**, por isso a equipe não pode começar a trabalhar. No Way-V aparece com "Aprovado? = Não", sem data de aprovação e na situação "A fazer"; ainda não tem registro na gestão do job (`OPE.009`/`OPE.010`).
**Onde aparece:** aba "Aguardando aprovação" do Extrato de Projeto do Pixoom.
**Uso:** é carteira, não represado. Na projeção de 2027 entra como promessa, com o mês que o responsável informar. O conjunto desses jobs é o **Pipeline de jobs**.

## Pipeline de jobs (Carteira em aprovação)
**Status:** Em validação (nome dado pelo Ti em 04/12/2026) · **Dono:** Operação
**Definição:** Conjunto dos jobs **Aguardando aprovação**: cadastrados na Central de Jobs (`OPE.002`), com valor, que o cliente ainda não aprovou para a equipe começar. Não é represado nem Previsto. O job sai do pipeline quando o cliente aprova (vira job em execução) ou quando é cancelado no Way-V.
**Nome:** "Pipeline de jobs" em títulos e abas; "Pipeline de jobs (Carteira em aprovação)" na primeira menção de textos longos.
**Medidas:** quantidade de jobs, valor `[fato]` e idade (dias desde o cadastro). O mês de faturamento informado pela operação é `[promessa]`.
**Onde aparece:** aba "Aguardando aprovação" do Extrato de Projeto do Pixoom; aba "Pipeline de jobs" das planilhas do bate.

## Renovação provável
**Status:** Rascunho · **Dono:** `[preencher]`
**Definição proposta:** Meses vazios de um contrato de recorrência que termina no ano, preenchidos com o último valor mensal + **7%** de reajuste e marcados como renovação provável até a confirmação do responsável.
**Uso aceito pelo Ti (04/12/2026):** os 7% servem só como estimativa na projeção de 2027, até a operação confirmar a renovação e o valor no bate.
**A validar:** os 7% valem também para projetos com mensalidade fixa (Tipo = Projeto)? A base é o último valor mensal?

## Projeção de receita 2027
**Status:** Rascunho (composição dita pelo Ti em 04/12/2026) · **Dono:** Ti
**Definição:** O que não entrou em 2026 (represado confirmado no bate) + o previsto para 2027 já lançado no Omie (Previsto) + a renovação provável informada pela operação (+7% como estimativa) + as promessas da operação. Cada parcela em coluna própria; promessa nunca soma com fato sem rótulo.
**Uso:** base para o Ti projetar, contra a estrutura de custos, quanto faturar a mais para a margem esperada e o bônus.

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
