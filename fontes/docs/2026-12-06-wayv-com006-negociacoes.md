# Fonte: Way-V · COM.006 (Negociação | Proposta)

## Identificação
| Campo | Valor |
|---|---|
| Sistema | Way-V |
| Relatório / formulário | `COM.006. Negociação \| Proposta` (template `68992e1265832cb3a719abc7`) |
| Gerado em / por | API do Way-V, só leitura (ferramenta `obter_registros_formulario_simplificado`), pela torre |
| Data e hora das cargas | 06/12/2026 17:26 (Brasília). Registro mais recente atualizado em 05/12/2026 00:01 |
| Filtros aplicados | U.N. de execução = SOLUTO REGULATÓRIOS (`6903655158a741a1b25307b6`). Para a rodada: `Status do negócio = Aberta` |
| Fora da carga | U.N. TESTES e a outra U.N. que o formulário aceita (`6810deb654f0bbb47758c9f2`, presumida Ávita). A Ávita Care fica fora do bate da Soluto |
| Evidência | `com006_abertas.json` nos arquivos do projeto (`iniciativas/2026-12-orcamento-receitas/negociacoes/`), fora do Git por ter dados de clientes |

## O que é
Funil comercial da Soluto: cada registro é uma negociação, do primeiro contato à proposta internalizada. Quando fecha, vira projeto no `OPE.001`. As negociações **abertas** são propostas que ainda não viraram projeto e, por isso, não aparecem no Pixoom, no Omie nem no bate do Orçamento de Receitas.

## Campos usados `[regra]`
| Coluna da planilha | Campo do COM.006 | Preenchimento nas 52 abertas |
|---|---|---|
| Cliente | Nome fantasia (Cliente) | 52 |
| Nº da proposta | Nº da Proposta (sem ponto: `20262224` = `2026.2224`) | 52 |
| Serviço | Objeto da proposta | 51 |
| Área (define o destinatário) | Área (EPD, LEGALIZAÇÃO, QUALIDADE, GET) | 50 |
| U.N. comercial | Unidade de negócio (ex.: EPD - HC, LEG, QLD) | 50 |
| Etapa no Way-V | Etapa da proposta | 51 |
| Responsável pela negociação | Responsável pela negociação | 51 |
| Valor no Way-V | Valor estimado da proposta | 2 (um deles = 0) |
| Data de fechamento prevista | Data de fechamento prevista | 48 |
| Proposta enviada ao cliente em | Data do 1º envio da proposta para o cliente | 25 |
| Aberta no Way-V em | `created_at` | 52 |

Outros campos com valor: Valor da Proposta Aprovada e Valor total a ser Faturado existem, mas só em negociações fechadas (30 e 25 registros). A seção "Programação de faturamentos (antiga)" é legado.

## Situações
| Campo | Valores |
|---|---|
| Status do negócio | Aberta, Fechado, Perdido |
| Etapa da proposta | Entrar em contato, Contactado, Reunião, Proposta, Negociação, Em formalização, Validação Jurídico, Internalizada, Encerrada |
| Status do registro (Way-V) | in_progress, approved, rejected, expired, blocked |

Regra observada `[fato]`: Aberta ≈ in_progress, Fechado ≈ approved, Perdido ≈ rejected. Há exceções (ver números).

## Números da carga `[fato]`
| | Registros |
|---|---|
| COM.006 na U.N. Soluto | 882 |
| Perdido | 503 |
| Fechado | 327 |
| **Aberta** | **52** |
| Abertas por área: EPD / LEG / QLD / sem área | 13 / 29 / 8 / 2 |
| Abertas por etapa: Proposta / Negociação / em branco | 29 / 21 / 2 |
| Abertas com data de fechamento prevista vencida (antes de 06/12/2026) | 23 |
| Abertas sem envio da proposta ao cliente | 27 |
| Abertas com registro rejeitado ou expirado no Way-V | 2 |
| Abertas que já aparecem no Pixoom (Orçamento 2026, 2027 ou Extrato, exports de 02/12) | 0 |

## O que não soma com
- A "Expectativa 2027" da aba Clientes 2027 do bate: a resposta da operação sobre uma negociação é `[promessa]` e fica em coluna e planilha separadas.
- O Previsto do Omie: negociação aberta não tem contrato nem previsão lançada.

## Achados `[achado]`
1. **O funil não tem valor.** Só 2 das 52 negociações abertas têm "Valor estimado da proposta". Sem isso, o pipeline comercial não é mensurável no sistema e depende do bate. Controle candidato: valor obrigatório a partir da etapa Proposta.
2. **Datas vencidas.** 23 abertas têm data de fechamento prevista no passado, e uma usa 01/01/2500 como data. O funil está desatualizado ou as datas não são revisadas.
3. **Status incoerente.** 2 registros com Status do negócio = Aberta estão rejeitados ou expirados no Way-V; 2 com Perdido seguem em andamento.
4. **Área vazia.** 2 abertas sem Área nem U.N.

## Perguntas sobre o racional `[a confirmar]`
- [ ] Quem é dono do COM.006 (comercial) e quem deve manter Status, Etapa e datas?
- [ ] A Área do COM.006 é a área que executa? Há negociações de EPD e QLD conduzidas pela gestora de LEG.
- [ ] O valor da proposta mora em outro lugar (SharePoint, CRM-Active)?
