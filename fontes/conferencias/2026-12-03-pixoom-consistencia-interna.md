# Conferência: exports do Pixoom × eles mesmos (consistência interna)

**Conclusão:** confere com ressalvas. As contas de cada export fecham com a própria base, mas os dois painéis do Pixoom ligam nota e job de jeitos diferentes, e por isso o a faturar 2026 (R$ 2,69 mi) é um **teto**, não o represado. Esta conferência **não** compara com o Way-V e o Omie; isso é a etapa 1 do plano.

## Escopo
- Relatórios (cópias de trabalho; os arquivos não são versionados):
  - `receitas-por-job-2026` · gerado 02/12/2026 16:10
  - `receitas-por-job-2027` · gerado 02/12/2026 16:12
  - `jobs-pendentes-de-faturamento-2026-12-02` · gerado 02/12/2026 16:19
- Cargas declaradas pela fonte: jobs Way-V 02/12 09:30 · OS Omie 02/12 14:54 · notas Omie 02/12 16:04.
- Origem: não consultada nesta etapa.
- Chave entre os dois painéis: nº do job (`NNNN.AA`).
- Cálculos: script Python sobre as abas Base e as três abas do Extrato. Evidências linha a linha em `2026-12-03-consistencia-exports-pixoom.xlsx` (arquivos do projeto, pasta da iniciativa; contém nomes de clientes).

## O que fecha `[fato]`

| Teste | Resultado |
|---|---|
| Painel 2026 × aba Base | REAL total R$ 9.864.069 = FATURADO R$ 7.175.288 + A FATURAR R$ 2.688.782. Mês a mês também fecha (julho e dezembro levam o a faturar). |
| PREV 2026 | Zero em todas as linhas. O plano de 2026 não foi carregado, então DIF e farol de 2026 não significam nada. |
| A faturar só em julho e dezembro | R$ 938 mil em julho e R$ 1,75 mi em dezembro, como a regra da aba Sobre diz. |
| Painel 2027 × Base | PREV R$ 2.121.920; FATURADO e A FATURAR zero. |
| Extrato, totais por aba | Pendentes 62 jobs / R$ 107 mil · A conferir 321 / R$ 1,86 mi · Aguardando aprovação 35 / R$ 168 mil. Batem com a ficha da fonte. |

## Onde não fecha

### 1. Os dois painéis ligam nota e job de formas diferentes `[fato]`

| | Jobs | A faturar |
|---|---|---|
| Nos dois relatórios | 406 | Orçamento R$ 2,22 mi · Extrato R$ 2,10 mi |
| Só no Orçamento (com a faturar > 0) | 154 | R$ 466 mil, sendo R$ 311 mil de 2025.1940 (Abbott/St. Jude) e R$ 55 mil de 2024.0020 (Sephora) |
| Só no Extrato | 12 | R$ 29 mil (jobs de 2025, sem data ou fora do ano) |
| Nos dois, com valor diferente | 48 | Orçamento R$ 118 mil acima. O Extrato reconhece "parte faturada" (ex.: 0795.26: falta R$ 2.033) onde o Orçamento vê faturado zero e cobra o job inteiro (R$ 9.500). |

`[hipótese]` O Extrato usa mais pistas para ligar a nota ao job (OS, parcelas, nota no projeto). O Orçamento só usa o nº do job escrito no texto da OS. Os 154 jobs que só o Orçamento cobra são, em boa parte, jobs que o Extrato já considera faturados.

### 2. Faturado atribuído acima do valor do job `[fato]`
74 jobs receberam mais faturado do que valem, somando **R$ 710 mil de excesso**. Exemplos: 0466.26 vale R$ 1.500 e recebeu R$ 33.800; 0115.26 vale R$ 5.300 e recebeu R$ 48.900. Quando a nota cita um job só, mas cobre vários, o valor inteiro cai nesse job e os outros continuam "a faturar".

Entre eles há 31 "jobs" com código fora do padrão `NNNN.AA` e valor zero (R$ 284 mil), como `2026` (Viatris, R$ 43.300) e `6761` (Align, R$ 61.461). `[hipótese]` São números de outra coisa (ano, OS, nota, job do sistema antigo) lidos como job.

### 3. Piso × teto do represado de jobs 2026 `[hipótese]`
Por proposta: piso = valor dos jobs abertos em 2026 − tudo o que a proposta faturou em 2026 (com e sem job), limitado ao a faturar.

| | Teto (Orçamento) | Piso |
|---|---|---|
| Com o job de R$ 1 mi da Sandoz | R$ 2,69 mi | R$ 1,51 mi |
| Sem a proposta 2026.2171 (Sandoz) | R$ 1,59 mi | R$ 0,42 mi |

O piso subestima onde a proposta também cobra mensalidade fixa. Serve só para dimensionar: o represado real, sem a Sandoz, deve estar entre R$ 0,4 mi e R$ 1,6 mi, e quem fecha essa faixa é o bate.

### 4. O "Em branco no Way-V" esconde o maior valor `[fato]`
A aba "Em branco no Way-V" mostra só faturado (R$ 72 mil). Mas R$ 1,17 mi do **a faturar** está com Tipo em branco: o job de R$ 1 mi e o de R$ 97 mil da Sandoz (projeto `20262170`/`20262171`) e R$ 48,6 mil da Adalvo (2025.1924, "projeto não encontrado no Way-V").

### 5. O filtro do Extrato não vale para "A conferir" `[fato]`
O cabeçalho diz "Execução: concluído e em andamento", mas a aba A conferir traz 37 jobs "Sem execução" (R$ 1,18 mi, incluindo a Sandoz e os testes).

### 6. Testes e lixo de cadastro `[fato]`
- 22 jobs "TESTE SERVIÇO" / "Detalhe do Teste de Serviços" no Orçamento (R$ 28 mil); 30 no Extrato marcados "parece teste" (R$ 35 mil). Concentrados em 2018.0033 (GE/Abbott).
- Projeto "TESTE 2" na Ávita, na aba Em branco.
- Jobs com código de 2026 e aprovação em 2025 (ex.: 0226.26 aprovado em 12/10/2025).
- 3 jobs com prefixo `A.` (Ávita) entram no Orçamento; o Extrato declara que a Ávita está fora.

### 7. Previsão 2027 `[fato]`
- PREV R$ 2,12 mi: 78% Recorrência, 17% Projeto, 5% Job. Por área: QLD 69%, LEG 24%, EPD 6%.
- Cai de R$ 257 mil (jan) para R$ 130 mil (out–dez). A média faturada de jan–nov/26 foi R$ 631 mil/mês.
- **Recorrências que faturaram em nov/26 e não têm PREV 2027:** STERIS 2025.1671 (R$ 28.600/mês) e Sandoz 2023.0271 (R$ 3.718/mês). Juntas, R$ 388 mil/ano fora da previsão.
- 12 projetos do tipo Projeto faturaram em nov/26 e não têm PREV 2027 (ex.: Abbott 20262191, Steris 20262155, Natura 20262125). Pode ser fim de escopo; o bate confirma.
- Linhas de PREV que terminam antes de dezembro/2027: 18 (Recorrência, Projeto e Job), de fevereiro (Duracell, Viatris, Solventum) a setembro (GCA 2025.1684 e 2025.1682). São os candidatos aos +7%.
- Reajustes já embutidos no PREV: GCA 2025.1701 de R$ 35.277 para R$ 38.805 (+10%); Suzano +5,4% a partir de julho. Roche 2025.1950 cai de R$ 30.250 para R$ 13.750/mês.
- No PREV 2027, as linhas aparecem como "Faturado sem job indicado", embora sejam previsão. Rótulo enganoso.

## Diferenças classificadas (entre os painéis)

| Classe | Qtde | Valor | Exemplo |
|---|---|---|---|
| regra | 154 + 48 | R$ 466 mil + R$ 118 mil | Orçamento cobra jobs que o Extrato já vê como faturados |
| regra | 12 | R$ 29 mil | Extrato inclui jobs de 2025 ou sem data |
| vínculo | 74 | R$ 710 mil de excesso | Nota de vários jobs lida num job só |
| cadastro | 3 projetos | R$ 1,17 mi a faturar | Tipo em branco (Sandoz, Adalvo) |
| teste | 22 a 30 | R$ 28 a 35 mil | 2018.0033 "TESTE SERVIÇO" |
| não explicada | — | — | A confirmar com quem mantém o Pixoom |

## Achados a abrir em `controles/`
- Leitura do nº do job na OS pega números que não são job (vínculo; reforça C-001).
- Tipo em branco em projetos com a faturar alto (reforça C-002).
- Testes em produção (C-003).
- Recorrência faturando sem previsão no ano seguinte (reforça C-004).
