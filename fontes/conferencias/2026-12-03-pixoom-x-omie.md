# Conferência: Pixoom (Orçamento de Receitas) × Omie

**Conclusão:** confere com ressalvas. O **faturado 2026** do Pixoom bate com o Omie ao centavo de janeiro a novembro (a única diferença é uma nota emitida depois da carga). O **PREV 2027** vem quase todo dos contratos de serviço do Omie, mas não só deles: R$ 130 mil de contratos ativos ficaram fora e R$ 39 mil entraram sem contrato. O **a faturar** do Orçamento está superestimado: 113 dos 154 jobs que só ele cobra (R$ 420 mil) já têm nota emitida que cita o job.

## Escopo
- Relatórios (cópias de trabalho nos arquivos do projeto, não versionadas):
  - `receitas-por-job-2026` · gerado 02/12/2026 16:10 · notas Omie carregadas 02/12 16:04
  - `receitas-por-job-2027` · gerado 02/12/2026 16:12
  - Lista dos 154 jobs: aba "1 Só no Orçamento" de `2026-12-03-consistencia-exports-pixoom.xlsx`
- Origem: Omie, API, **somente leitura** (Listar*), extração em 03/12/2026 entre 16:02 e 16:10 (Brasília). Métodos: `ListarNFSEs`, `ListarOS`, `ListarContasReceber`, `ListarContratos`, `ListarProjetos`, `ListarClientesResumido`. Empresa: SOLUTO (CNPJ emissor único nas notas).
- Corte: notas emitidas até 02/12/2026 (D-1).
- Chaves: mês de emissão (faturado); proposta/projeto e cliente × valor mensal (PREV); nº do job no texto da OS (jobs).
- Evidência linha a linha: `iniciativas/2026-12-orcamento-receitas/2026-12-03-conferencia-pixoom-omie.xlsx` nos arquivos do projeto (tem nomes de clientes).
- Scripts: `iniciativas/2026-12-orcamento-receitas/omie/` nos arquivos do projeto.

## 1. Faturado 2026

### Totais
| Medida | Pixoom | Omie (até 02/12) | Diferença |
|---|---|---|---|
| Notas | 588 | 589 | 1 |
| Valor | R$ 7.175.287,54 | R$ 7.203.763,54 | R$ 28.476,00 |

### De onde vem o FATURADO `[regra]` (inferida, bate ao centavo em 11 meses)
FATURADO = NFS-e autorizadas no módulo de notas do Omie (489 notas, R$ 5,99 mi) **+** títulos lançados à mão no contas a receber (origem `MANR`) em categoria de receita de serviço `1.01.*`, não cancelados (100 títulos, R$ 1,22 mi), pela data de emissão. Títulos manuais de outras categorias (`1.05.*` reembolsos e juros, `1.02.*`) ficam fora.

### Diferenças classificadas
| Classe | Qtde | Valor | Exemplo |
|---|---|---|---|
| tempo | 1 | R$ 28.476,00 | NF 794, emitida 02/12 às 17:26, depois da carga das 16:04 |
| regra | 0 | 0 | |
| não explicada | 0 | 0 | |

### Achado: 17% do faturado não passa pelo módulo de notas `[fato]`
R$ 1,22 mi do faturado 2026 existe no Omie só como título manual com o nº da nota digitado. Janeiro inteiro (R$ 466 mil), a maior parte de abril (R$ 540 mil) e parte de maio (R$ 119 mil). No módulo NFS-e, janeiro só tem 15 RPS sem número de nota (status C), ou seja, as notas foram emitidas fora do Omie. Um título de nov/26 (R$ 24.134,99, GC Aesthetics) nem tem número de nota.
Consequência: essas notas não têm OS, então **nenhuma delas pode citar job**. Parte do "sem job indicado" de 2026 vem daí, não de erro de digitação.

## 2. PREV 2027

### Totais
| Medida | Pixoom | Contratos ativos no Omie | Diferença |
|---|---|---|---|
| Linhas / propostas | 24 | 22 | |
| Valor 2027 | R$ 2.121.920,13 | R$ 2.212.504,68 | −R$ 90.584,55 |

### Leitura `[fato]`
| Classe | Propostas | PREV Pixoom | Observação |
|---|---|---|---|
| Igual ao contrato, mês a mês | 12 | R$ 580.786,30 | |
| Igual, mas o nº do projeto no Omie é outro | 6 | R$ 1.502.133,83 | Cytiva 2025.1776 = Omie 2024.0029; GCA 2025.1701 = Omie 2022.0120; GCA 2025.1682 = 2023.0216; GC Aesthetics 2025.1684 = 2023.0218; Boticário 2025.1845 = 2025.0021; Solventum 2025.1801 = 2024.0111 |
| Só no Pixoom (sem contrato ativo em 2027) | 6 | R$ 39.000,00 | JOTEC 2025.1620 R$ 30 mil (out–dez, sem contrato); Abbott 2025.1960, 20261995/96/97 (contas a receber de jan/27 cancelados; contrato 20261997 terminou em 31/10/26); CMR 20261986 (contrato com situação 99) |
| Só no Omie (contrato ativo fora do PREV) | 4 | R$ 129.584,55 | GE 2018.0033.01 (R$ 22.259,55 em jan/27); STERIS 20262155 (R$ 45 mil) e 20262090 (R$ 22,5 mil); GCA 20262077.00 (R$ 39.825) |

`[hipótese]` O PREV é montado a partir dos contratos de serviço do Omie, mas por outro caminho (possivelmente o lançamento previsto de cada contrato ou uma foto anterior). Por isso entra o que foi cancelado depois e falta o que foi criado ou estendido recentemente. Quem mantém o Pixoom confirma (pergunta P7).

`[fato]` O contas a receber com vencimento em 2027 (R$ 937 mil) é de notas já emitidas com prazo longo, não de previsão. Não é fonte do PREV.

## 3. Os 154 jobs que só o Orçamento cobra (R$ 465.545,19)

Regra nossa `[regra]`: o script lê o texto de cada OS do Omie, entende listas (`0062, 0063 e 0066.26`), faixas (`6763 a 6781`), ano com 2 ou 4 dígitos (`054.2026`) e números sem ano no formato `0094` (assume o ano da OS), e só aceita a OS do mesmo cliente ou projeto.

| Resultado | Jobs | A faturar no Orçamento |
|---|---|---|
| OS do cliente cita o job e a nota foi emitida | 113 | R$ 419.566,12 |
| Nenhuma OS do cliente cita o job | 41 | R$ 45.979,07 |

- **Abbott/St. Jude 2025.1940:** 56 de 57 jobs já têm nota (R$ 308.600). O Orçamento não leu porque a OS lista vários jobs com o ano só no último (`JOBs Nºs 0107, 0108 ... e 0115.26`) ou sem ano (`0094, 0095 ... 0106`). Falta só o job legado 6712 (R$ 2.500, em andamento). `[fato]`
- **Sephora 2024.0020:** 34 jobs com nota (R$ 25.432). Os 28 restantes (R$ 30.060) são jobs com número do sistema antigo (6627 a 6754), concluídos, que nenhuma OS cita pelo número. `[hipótese]` Estão na OS 2467 "JOBs SUMMER 2026 Registration" (R$ 43.300, 12/02/2026).
- O resto (R$ 13 mil) é Ávita/Adalvo, GE 2018.0033, STERIS, Cosnova e Olympus, valores pequenos; detalhe no xlsx.

`[fato]` Isso confirma a hipótese da conferência interna: o a faturar do Orçamento é teto, e o leitor de job do Pixoom perde listas e números sem ano. Os 113 jobs com nota saem do bate como "faturado, confirmar baixa no Way-V", não como "a faturar".

## 4. STERIS 2025.1671 e Sandoz 2023.0271 `[fato]`

| Pixoom | Contrato no Omie | Vigência | R$/mês | Leitura |
|---|---|---|---|---|
| STERIS 2025.1671 | 2022.0070.04 (6º aditivo; projeto Omie 2022.0070.00) | 01/06 a 30/11/2026 | 28.600 | Venceu em 30/11/2026 sem renovação lançada. Última nota 743, em 09/11. Não há nota em dezembro nem PREV 2027. |
| Sandoz 2023.0271 | 2023.0271.00 (item "Parcela 12/12") | 01/05 a 31/12/2026 | 3.718 | Termina com a 12ª parcela (NF 800, 03/12/2026). Nenhum contrato para 2027. |

A ausência no PREV 2027 está certa em relação ao Omie. A pergunta é de negócio: renovam? Se sim, alguém precisa lançar o contrato no Omie. A STERIS tem dois contratos novos (20262090 e 20262155, alteração de endereço) que vão até jun/27, mas são outro escopo e valor.

## Achados para `controles/`
- **C-005 (novo):** notas emitidas fora do Omie e lançadas só como título manual (R$ 1,22 mi em 2026). Sem OS, não há vínculo com job nem projeto confiável.
- **C-001 (reforça):** o texto da OS não tem formato fixo para o job; o Pixoom perde listas e números sem ano (R$ 420 mil aparecem como a faturar mas já foram faturados, só nos 154 jobs).
- **C-004 (reforça):** STERIS 2022.0070.04 venceu em 30/11/2026 sem renovação e sem aviso.
- **Cadastro:** o nº do projeto no Omie difere da proposta no Way-V em 6 recorrências que somam R$ 1,5 mi do PREV 2027 (ex.: Cytiva 2024.0029 × 2025.1776).
