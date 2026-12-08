# Roteiro do bate de EPD com a Grasiele (09/12/2026)

> Reunião de 65 minutos do Ti com a Grasiele Gonçalves (gerente de EPD), para fechar a planilha do bate da área. A pauta com os lotes fica em `pauta-bate-epd-2026-12-09.xlsx`, nos arquivos do projeto (`iniciativas/2026-12-orcamento-receitas/bate/reuniao/`), fora do Git. Script: `bate/scripts/pauta_epd.py`.

## A ideia

**Ajuste do Ti (08/12):** a reunião preenche a **própria planilha que a Grasiele recebeu por e-mail**, com ela compartilhando a tela e digitando. A pauta em lotes é só a cola do Ti (ordem, perguntas e o que o Omie mostra), não é mostrada a ela. Na aba Jobs, filtrar por Projeto e preencher o lote de uma vez (Ctrl+Enter); só "parte" desce linha a linha.

A planilha de EPD tem 183 jobs, 41 liberações paradas e 33 jobs no Pipeline de jobs. Linha a linha não cabe numa reunião. A pauta junta as linhas em **41 lotes por projeto**, com uma pergunta fechada por lote. **14 lotes vão para a reunião**; eles cobrem quase todo o valor. Os outros 27 são pequenos e ficam com a equipe até sex 11/12.

| Bloco | Lotes na reunião | Valor nesses lotes | Valor do bloco |
|---|---|---|---|
| Liberações paradas | 4 de 6 | R$ 458 mil | R$ 463 mil |
| Jobs | 7 de 29 | R$ 209 mil | R$ 273 mil |
| Pipeline de jobs | 3 de 6 | R$ 142 mil | R$ 159 mil |

`[fato]` Planilha `bate-epd-2026-12-07` (Pixoom de 02/12, Way-V de 04/12) e notas do Omie lidas por API em 08/12/2026, só leitura.

## Regras do jogo

1. **Elas respondem com o que têm**: e-mails com o cliente, PO e proposta. Ninguém abre o Omie. Quando a pergunta depende do Omie, a torre traz a informação pronta (aba Notas: texto da nota com o PO do cliente).
2. **Resposta por lote**: "Sim, todos" ou "Não, nenhum" fecha o lote. Só "Parte" manda a equipe abrir os jobs na planilha da área.
3. **Não travar**: se ela não souber, a resposta é "Equipe confirma", com o nome de quem confirma.
4. **Rótulo**: tudo o que ela disser é `[promessa]`, com nome e data. Não soma com o Previsto do Omie.
5. **Sem auditoria**: o tom é de "o sistema não mostra isso, você sabe". Os achados de processo (liberação parada, nota sem nº do job) a torre corrige depois na origem, não na reunião.

## Pauta

| # | Bloco | Min | Pergunta fechada |
|---|---|---|---|
| 1 | Abertura: combinar o jeito | 5 | Topa responder por lote e deixar o detalhe para a equipe? |
| 2 | Liberações paradas | 10 | A parcela já pode ser aprovada? Em que mês fatura? |
| 3 | Jobs: lotes de R$ 10 mil ou mais | 20 | O lote inteiro: Sim, todos / Não, nenhum / Parte |
| 4 | Notas para reconhecer | 5 | Esta nota cobre estes jobs? |
| 5 | Pipeline de jobs | 8 | O cliente vai aprovar? Mês? Ou cancelar no Way-V? |
| 6 | Recorrência e projetos mensais 2027 | 5 | Renova? Valor? A partir de quando? |
| 7 | Clientes 2027: os 10 maiores | 7 | Quanto espera faturar com o cliente em 2027? |
| 8 | Fechamento | 5 | Quem preenche o resto, e até sex 11/12 |

## O que levar já pensado

- **Brazil Regulatory 2025.0016.02, job 5273, parcela 2/2** `[hipótese]`: está como R$ 3.450,01 no FIN.001 legado e R$ 345.001,00 no FIN.001 novo. Parece a vírgula perdida na migração de 10/11. Se for isso, as liberações paradas de EPD caem de R$ 463 mil para cerca de R$ 122 mil. Pergunta para a Brenda: qual o valor da 2ª parcela na proposta? Se confirmar, corrigir no Way-V (com aprovação do Ti).
- **STERIS 2021.0119**: 24 jobs (R$ 74 mil) num projeto que tem contrato mensal no Omie, mais 26 liberações 2/2 paradas (R$ 77 mil). Uma pergunta resolve o primeiro lote: o contrato mensal cobre esses jobs?
- **Auto Suture 2023.0021**: 18 jobs (R$ 12,7 mil) e uma nota de R$ 91.069 (19/08/2026) com o texto "JOBs Consultoria Anvisa, parcela única, PO 4201546361". Pergunta: esse PO cobre esses jobs?
- **Sephora 2024.0020**: 38 jobs sem nota (R$ 34 mil), com a Mirella. As notas da Sephora citam o PO do cliente. Pergunta: quais desses jobs já têm PO?
- **Cosnova**: a nota que o Pixoom liga ao projeto 2025.0055 cita a proposta 2025.0027. Pode ser ligação errada do Pixoom. É para a torre conferir, não para a reunião.

## Depois da reunião

1. A Grasiele devolve a planilha da área por e-mail; o Ti salva em `raw/.../bate/respostas/`.
2. A torre consolida as respostas (etapa de consolidação do plano do bate).
3. Os lotes "Parte" e "Equipe confirma" seguem com a equipe até sex 11/12.
4. O que for faturar em dez/26 vai para o Marcos antes do fechamento.
5. Achados para `controles/`: valor da migração (5273), liberações 2/2 abertas pela migração, notas sem nº do job.
