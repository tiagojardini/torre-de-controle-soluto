# Plano do bate com a operação

> Etapa 5 do `plano.md`, adiantada. **Não depende da reunião com a Gisele.** O xlsx pergunta o que só a operação sabe; as respostas da CEO (`perguntas.md`) entram depois como filtro na consolidação. Formato de cada aba em `especificacao.md`.

## Por que dá para não esperar a CEO

| Pergunta pendente com a CEO | Como o bate se protege |
|---|---|
| Recorte do represado (só 2026 ou qualquer ano; entram A fazer e Aguardando?) | O xlsx leva **todos** os jobs abertos, com colunas Ano de abertura e Situação. A consolidação filtra. |
| Sandoz R$ 1 mi é receita? | Fora do xlsx. Uma pergunta direta à responsável (Jocilaine), não à área. |
| 7% só para Recorrência? | O xlsx mostra o valor sugerido +7% só para Recorrência e pergunta "Renova? / Valor esperado" para Recorrência **e** Projeto mensal. |
| Janela da média histórica | A aba 3 mostra o faturado 2026 por cliente (fato). A média com outra janela entra depois, sem mudar a pergunta. |
| U.N. ou área | Um arquivo por área (EPD, LEG, QLD, GET), como o Ti anotou ("filtrar por área"). |

## O que entra

| Aba | Itens | De onde | Volume aproximado |
|---|---|---|---|
| 1 · Jobs (represado) | Pendentes + A conferir + Aguardando aprovação do Extrato, mais os 154 jobs que só o Orçamento cobra | Extrato e Orçamento de 02/12/2026, depois da triagem | ~550 jobs antes da triagem |
| 2 · Recorrência e projetos mensais 2027 | 18 linhas de PREV que terminam antes de dez/27, 2 recorrências sem PREV 2027 (STERIS 2025.1671, Sandoz 2023.0271), 12 projetos que faturaram em nov/26 sem PREV 2027, Roche 2025.1950 (queda) | Orçamento 2026 × 2027 | ~33 linhas |
| 3 · Clientes 2027 (jobs) | Clientes com job em 2026 | Orçamento 2026 | `[contar após triagem]` |

**Antes de enviar, separar quem deve responder (novo, a partir dos manuais de faturamento).** Pelo fluxo Job → FIN.001 → FIN.002 → OS → NF (`fontes/docs/2026-12-03-processo-faturamento-wayv-omie.md`), cada job pendente cai em um de três lugares:

| Onde o job parou | Quem responde | Como sabemos |
|---|---|---|
| Sem FIN.001 (operação não liberou a parcela) | Operação, no xlsx do bate | Way-V: job sem FIN.001 |
| FIN.001 liberado, FIN.002 pendente, "precisa de ajuste" ou sem OS | Marcos (Financeiro), numa lista à parte | Way-V: situação do FIN.001/FIN.002 |
| OS aberta sem nota, ou OS cancelada | Marcos | Omie: OS do `FIN.002 #N` |

Isso tira da operação o que não é dela e encurta o xlsx. Exige ler FIN.001 e FIN.002 no Way-V (só leitura). Se a leitura atrasar, o xlsx sai sem esse corte e a pergunta "Situação real" ganha a opção "liberei no Way-V (FIN.001)".

Sai antes de enviar (triagem, etapa 4): testes (2018.0033 e "TESTE SERVIÇO"), Sandoz 2026.2171, jobs que casam com nota de mesmo valor e data, códigos que não são job (`2026`, `6761`...).

## Quem recebe `[fato]` (Extrato, antes da triagem)

| Área | Responsáveis com jobs | Jobs | A faturar |
|---|---|---|---|
| EPD | Grasiele Gonçalves, Brenda Mendoza, Giovanna Oliveira, Jessica Todesquini, Mirella Andrade, Akiza Amorim, Giovana Ravagnani, Giovana Festuccia, Tiago Oliveira (testes), Sem responsável | 377 | R$ 806 mil |
| LEG | Beatriz Mendes, Julia Maria Gomes, Petra Ferronato, Vitor Gomes dos Santos, Natália Correa, Thales Correa | 29 | R$ 125 mil |
| QLD | Jocilaine Carvalho de Araujo (Sandoz), Paula Sousa, Fernanda Bileki, Amanda Silva Souza | 11 | R$ 1,20 mi (R$ 1,10 mi é Sandoz) |
| GET | — | 0 | — |

Os 154 jobs que só o Orçamento cobra não trazem responsável. O responsável sai do Way-V (formulário OP) na geração.

EPD concentra 90% das linhas. Para não afogar ninguém, projetos com mais de 20 jobs (Sephora 2024.0020, Abbott/St. Jude 2025.1940, STERIS 2021.0119, GE 2018.0033) ganham **uma linha de resumo por projeto** no topo ("Tudo faturado? S/N/Parte"), e só se a resposta for "Parte" a pessoa desce aos jobs.

## Perguntas fechadas (aba 1)

1. **Situação real** (lista): já faturado · já liberei no Way-V (FIN.001) · vai faturar · não vai faturar (cancelado/cortesia) · não sei.
2. Se já faturado: **nº da NF** (texto curto). Isso resolve os 154 jobs e o "A conferir" sem precisar de nós.
3. Se vai faturar: **quanto** (R$) e **mês** (dez/26, jan/27 ... dez/27).
4. **Motivo** de não ter faturado (lista): aguarda cliente · aguarda Anvisa/órgão · aguarda liberação interna · aguarda parcela/marco · cancelado · outro.

As respostas entram como `[promessa]`, com nome e data de quem respondeu. Nunca somam com o PREV na mesma coluna.

## Calendário proposto

| Quando | O quê | Quem |
|---|---|---|
| até sex 04/12 | Triagem (etapa 4), responsáveis e situação do FIN.001/FIN.002 no Way-V | Claude |
| sex 04/12 | Lista do Financeiro (liberado e não faturado) para o Marcos | Ti |
| seg 07/12 | Ti revisa um xlsx de amostra (EPD) e aprova o formato | Ti |
| seg 07/12 | Envio dos 3 arquivos por área | Ti |
| qui 10/12 | Lembrete a quem não respondeu | Ti |
| sex 11/12 | Prazo de resposta | Operação |
| seg 14/12 | Consolidação: represado real, mês previsto, previsão 2027 por fonte (Previsto · Renovação provável · Promessa) | Claude |

A pressa vem do faturamento de dezembro: o que "vai faturar em dez/26" precisa chegar ao Marcos antes do fechamento.

## Decisões do Ti (04/12/2026) — substituem o arquivo por área
- **Uma planilha por responsável de job** e **uma para o Marcos** (o que já foi liberado e não faturou). Cada pessoa informa a expectativa de realização quando não há contrato ou previsão, e se a recorrência renova.
- Jobs sem responsável, com "A definir" ou no nome do Ti vão para uma planilha "A distribuir", que o Ti repassa.
- Recorrência e Clientes 2027 vão para quem tem mais jobs da proposta ou do cliente `[regra]`; sem jobs, para a referência da área (EPD Grasiele, LEG Natália, QLD Paula).

## Corte operação × Financeiro (Way-V lido em 04/12/2026, só leitura) `[fato]` + `[regra]`

Fonte: FIN.001 legado (`OLD_FIN.001`, 529 registros de 2026), FIN.001 novo (112) e FIN.002 novo (47), Soluto e Ávita. Os 32 FIN.002 bloqueados são filhos de cobranças agrupadas (regra do Pixoom Fatura), não pendências. A migração de 10/11 copiou liberações do legado para o FIN.001 novo; as duplicatas (job + parcela + valor) foram contadas uma vez.

**Regra:** liberado = soma das parcelas com "Aprovação para faturamento = Sim". Do a faturar do Pixoom, a parte até (liberado − faturado) é do Financeiro; o resto é da operação.

| Para quem | Jobs | Valor | O que responde |
|---|---|---|---|
| Operação (EPD 183 · LEG 13 · QLD 3) | 199 | R$ 352 mil não liberados (EPD R$ 273 mil · LEG R$ 35 mil · QLD R$ 44 mil) | Marco atingido? Quanto e quando fatura? |
| Operação: Pipeline de jobs (fora do represado) | 35 | R$ 168 mil (valor do job) | O cliente vai aprovar? Mês de faturamento? Cancelar no Way-V? |
| Marcos: liberado e sem nota | 231 | R$ 464 mil | Já faturou (NF)? Quando? O que trava? |
| Marcos: já faturados (confirmar) | 113 | R$ 420 mil | Confirma a baixa |
| Marcos: FIN.002 concluído sem OS | 3 cobranças | R$ 5 mil | O que falta |

Os 35 jobs Aguardando aprovação saíram da aba Jobs e foram para a aba "Pipeline de jobs" (Brenda 20, Grasiele 9, Jessica 4, Beatriz 1, Petra 1). Um deles, Aeskins 0280.26, tem valor de job de R$ 11 no Way-V e liberação de R$ 4.950: saiu da planilha do Marcos e ficou com nota para conferir.

Achados:
- **Liberações paradas:** 50 FIN.001 abertos e não aprovados (R$ 668 mil), quase todos criados pela migração de 10/11. Inclui Brazil Regulatory 2025.0016.02 (R$ 345 mil, parcela 2/2), Abbott 2025.0011 (R$ 100 mil, no nome do Ti) e Sandoz 0833.26 (R$ 97 mil, "faturar após a emissão do COA"). Vão na aba "Liberações paradas" de cada responsável. 20 outros abertos já têm a mesma parcela aprovada: sobra da migração, a limpar.
- **Valor liberado ≠ valor do job** em 93 jobs (ex.: Sephora 0874.26, job R$ 513 no Pixoom, FIN.001 de R$ 1.539). O valor do job mudou depois da liberação, ou a liberação usou outro valor.

## Decisões do Ti (03/12/2026)
- Um arquivo por área macro, com uma pessoa de referência: **LEG** Natália Correa · **EPD** Grasiele Gonçalves e Brenda Mendoza · **QLD** Paula Sousa. O xlsx mantém a coluna Responsável do job.
- Os 154 jobs que só o Orçamento cobra **entram** no bate.
- Quem envia: **o Ti**.

## (Respondido) O que confirmar com o Ti antes de gerar os xlsx finais
- Um arquivo por **área** (com filtro por responsável) ou um por **responsável**? Recomendação: por área, como anotado na reunião.
- Os 154 jobs que só o Orçamento cobra entram no bate (recomendado) ou esperam a resposta de quem mantém o Pixoom?
- Quem envia: o Ti, ou a Fernanda como revisora do fluxo?

## Onde estão as planilhas
**Decisão do Ti, 04/12/2026: uma planilha por departamento, respondida pelo gestor da área.** Motivo: há questões comerciais e valores que nem todos na equipe podem ver. Substitui a planilha por pessoa.

| Planilha | Vai para | Equipe incluída |
|---|---|---|
| `bate-epd` | Grasiele e Brenda (uma revisa a outra) | Giovana Festuccia e Giovana Ravagnani (saíram do time, aparecem marcadas), Mirella Andrade, Jessica Todesquini, Akiza Amorim, Grasiele, Brenda, Giovanna Oliveira |
| `bate-leg` | Natália Correa | Petra Ferronato, Beatriz Mendes, Julia Maria Gomes, Vitor Gomes dos Santos, Natália |
| `bate-qld` | Paula Sousa | Paula |
| `bate-financeiro-marcos` | Marcos | Liberado e sem nota, já faturados, concluído sem OS |
| `bate-a-distribuir-ti` | Ti | Sobra: liberação parada Abbott 0011.25 (FIN.001 novo, parcela 1/3, R$ 100 mil, criada pelo Ti em 10/11/2026). A Wider foi para o LEG (Ti, 04/12). |

**Distribuição do Ti em 04/12/2026:**
- 0722.26 GE saiu do bate. A operação de LEG finalizou o job sem liberar a parcela, porque o contrato da GE passou a ser de recorrência: antes era cobrado por job. O Ti está checando se a mudança vale para todas as áreas e desde quando. Isso define o que fazer com os outros jobs do projeto 2018.0033. Os outros jobs do projeto GE 2018.0033 que estão no bate levam uma nota pedindo para confirmar se também estão cobertos. 0306.26 Avenue Hoche vai para a Akiza (EPD). 0086.26 Cosnova foi posto com a Akiza por ser Cosnova; ela deve confirmar.
- 0366.26 Higia foi cancelado. Vai no bate da EPD, na aba "Só para registro", fora da conta.
- Eram teste: 0068.26, 0070.26, 0028.25 e 0835.26 (este confirmado pela CEO). Ver decisao-001.
- A Ávita Care fica fora do bate (0833.26). A CEO pega com a Joci a planilha de realizado e previsto. Ver decisao-002.

Cada planilha tem a coluna Responsável em todas as abas.

- Para enviar: `raw/iniciativas/2026-12-orcamento-receitas/bate/enviar-por-area-2026-12-07/` no repositório local do Ti (fora do Git). A pasta `enviar-2026-12-07/` (por pessoa) ficou obsoleta.
- As respostas voltam para `raw/iniciativas/2026-12-orcamento-receitas/bate/respostas/`, com o mesmo nome do arquivo enviado.
