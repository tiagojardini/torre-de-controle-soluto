# Fonte: processo de faturamento Way-V → Omie (integração Pixoom Fatura)

> Ficha de processo, montada a partir dos manuais que a Pixoom entregou à TI em 03/11/2026 (implantação entre outubro e novembro). **Tudo aqui é `[regra]` candidata:** os manuais podem estar desatualizados. Divergência entre manual e dado vira pergunta, não conclusão.

## Documentos lidos

| Documento | Data | Assunto |
|---|---|---|
| Manual Pixoom Fatura 1.4.2 (guia do Financeiro) | 26/10, atualizado 03/11/2026 | Agrupar, aprovar, incluir, retirar, desfazer, OS cancelada |
| Guia da configuração do Faturamento (T38) | 03/11/2026 | Campos do motor, estado em produção |
| Guia retirar, desfazer e devolver (T21/T22) | 03/11/2026 | Botões da cobrança-mãe e passos manuais |
| Resposta T31 (retirada da TAG Cliente) | 03/11/2026 | Cadastro de clientes Omie → Way-V |

## O fluxo, segundo os manuais

```
Job (OP) ──► FIN.001 ──────► FIN.002 (parcela) ──► Cobrança-mãe (opcional) ──► OS no Omie ──► NFS-e
Way-V        liberação        Way-V                FIN.002 novo, 2 a 60         criada ao       Financeiro
             da operação      Financeiro aprova    parcelas, mesmo cliente,     aprovar         (fora da
             ("Necessário PO?")                    projeto, CNPJ, PO, unidade   o FIN.002       integração)
```

| Regra | Efeito nos exports |
|---|---|
| A OS criada pela integração leva na descrição do serviço a linha `Projeto: … - Jobs: 0913.26 (1/2) - PO: …`, e em Observações `Way-V Import - FIN.002 #N` (desde 03/11/2026). | Só OS da integração citam o job de forma padronizada. Antes disso, o nº do job dependia de digitação. Explica parte das 453 notas sem job. |
| A OS sai com uma parcela à vista; a previsão de faturamento é o dia da inclusão. | — |
| Criar OS não comprova nota nem recebimento. | "Só OS aberta" no Extrato é um estado real do fluxo. |
| OS cancelada no Omie reprova o FIN.002 no Way-V em ~15 min; a parcela volta para "Aprovação pendente" e não é reagrupada sozinha. | Job pode voltar a represado depois de ter tido OS. |
| **Agrupamento (Ti, 04/12/2026):** parcelas de jobs com a mesma PO, projeto e cliente podem ser agrupadas no módulo Pixoom Fatura. O agrupamento cria um FIN.002 consolidado novo e **bloqueia os registros filhos** (5 parcelas → 1 consolidado + 5 bloqueados). Em 04/12, os 32 FIN.002 bloqueados da Soluto eram todos filhos de consolidados concluídos. | FIN.002 "bloqueado" não é pendência: a situação real é a do consolidado. |
| Agrupar não aprova nem emite nota. Retirar e desfazer não cancelam OS nem nota. | — |
| Motor só pega registros alterados depois de 28/09/2026 (`startsAt`). | Parcelas liberadas antes disso não entram na integração. |
| Recorrência não passa por aqui: é faturada direto no Omie (contratos). | Já documentado em `docs/sistemas.md`. |

## Estado medido pela Pixoom em 03/11/2026 `[fato]` da época

| O quê | Contagem |
|---|---|
| Liberações (FIN.001) | 7 concluídas · **71 precisam de ajuste** · 4 aguardando o Financeiro |
| Cobranças (FIN.002) | 3 concluídas · **75 precisam de ajuste** · 6 em cobrança agrupada |
| Cobranças-mãe | 7 encerradas · 2 concluídas · 14 precisam de ajuste |
| Formulários que o motor acompanha | O par de **homologação (HML)** de FIN.001/FIN.002; o banco de produção só tinha esse par |
| Cadastros | Soluto: tudo `live`, menos projetos (prévia). Ávita: tudo `live`, projetos com piloto de 1 |

## O que isso muda na leitura dos exports `[hipótese]`

1. **Parte do represado pode estar parada no faturamento, não na operação.** Em 03/11 havia ~146 registros FIN.001/FIN.002 "precisam de ajuste". Um job com FIN.001 liberado e sem nota é pendência do Financeiro/integração; o bate com a operação não resolve.
2. **O vínculo nota ↔ job deveria melhorar depois de 03/11, mas não melhorou no dado.** Faturado ligado a job: 25% em nov/26 e 3% em dez/26 (até 02/12), contra 13% a 20% nos meses anteriores (aba Base, 2026). Ou pouca coisa passou pela integração, ou o Pixoom (Orçamento) não lê a linha nova.
3. **O código "2026" lido como job** (Viatris, R$ 43.300) é compatível com a leitura do nº do projeto (`Projeto: 2026.xxxx`) como se fosse job.
4. **A chave melhor é o FIN.002, não o texto.** A OS da integração traz `FIN.002 #N`, e o FIN.002 traz os jobs com parcela. Ligar nota → OS → FIN.002 → jobs é mais confiável que ler o nº do job no texto.

## Perguntas `[a confirmar]` com o Ti
- [x] O motor ainda acompanha o par de formulários HML? **Não**: segundo o Ti (03/12/2026), todos já estão em produção e nomeados corretamente.
- [ ] Os ~146 FIN.001/FIN.002 "precisam de ajuste" de 03/11 foram resolvidos? Qual o número hoje?
- [ ] Quanto do faturamento de jobs de nov/26 saiu pela integração (OS com `Way-V Import - FIN.002`)?
- [ ] O Orçamento de Receitas lê a linha `Jobs: 0913.26 (1/2)` da descrição, ou outro campo da OS?
