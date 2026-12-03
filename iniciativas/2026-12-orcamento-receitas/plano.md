# Plano — Validação do Orçamento de Receitas

> O ciclo de trabalho aplicado a esta iniciativa. Marque cada passo ao concluir e registre no `log.md`.

## Etapa 0 · Alinhar com a CEO
> Não bloqueia o bate (decisão do Ti, 03/12/2026).
- [ ] Reunião curta com as perguntas de `perguntas.md` (recorte, formato, prazo, onde mora a verdade).
- [ ] Registrar as respostas como decisões em `decisoes/`.

## Etapa 1 · Conferir (os dados estão corretos?)
- [x] Consistência interna dos exports (`fontes/conferencias/2026-12-03-pixoom-consistencia-interna.md`).
- [ ] Extrair do Way-V os jobs (formulários OP) e projetos (`OPE.001`) criados até D-1.
- [ ] Extrair do Omie as OS, notas e previsões/contratos até D-1.
- [ ] Comparar com os exports do Pixoom: totais, contagem e os 20 maiores valores.
- [ ] Classificar diferenças (tempo, regra, vínculo, cadastro, teste, não explicada).
- [ ] Registrar em `fontes/conferencias/AAAA-MM-DD-orcamento-receitas.md`.

## Etapa 2 · Entender o racional
- [x] Ficha da fonte: Orçamento de Receitas (`fontes/docs/2026-12-03-pixoom-orcamento-de-receitas.md`).
- [x] Ficha da fonte: Extrato de jobs pendentes (`fontes/docs/2026-12-03-pixoom-jobs-pendentes.md`).
- [ ] Responder as perguntas `[a confirmar]` das fichas com quem mantém o Pixoom.

## Etapa 3 · Alinhar termos
- [ ] Levar ao glossário: Previsto/Internalizado, Promessa, Represado, Renovação provável, Média histórica, U.N. × Área.
- [ ] Aprovar com a CEO (decisões).

## Etapa 4 · Analisar
- [x] Triagem antes da operação (`bate/2026-12-03-triagem.md`): retirar testes, tratar o job de R$ 1 mi da Sandoz (2026.2171), casar por valor e data o "A conferir" com nota de mesmo valor, preencher Tipos em branco.
- [ ] Represado por projeto e responsável (Pareto).
- [ ] Contratos de recorrência que terminam em 2027 e os que faturaram em nov/26 mas não aparecem na previsão 2027.
- [ ] Média histórica por cliente (notas do Omie, janela a definir).

## Etapa 5 · Bater com a operação
- [x] Plano do bate (`bate/plano-do-bate.md`).
- [x] Gerar um xlsx por área conforme `bate/especificacao.md` (03/12/2026).
- [ ] Enviar, cobrar, consolidar as respostas (`[promessa]` com nome e data).

## Etapa 6 · Reportar e decidir
- [ ] Devolutiva à CEO (template `devolutiva.md`): represado real, previsão 2027 por fonte, decisões pedidas.
- [ ] Atualizar scorecard e indicadores.

## Etapa 7 · Fechar o ciclo
- [ ] Achados em `controles/` (vínculo nota ↔ job, Tipo em branco, testes, numeração de propostas).
- [ ] Correções lançadas no Way-V/Omie (com aprovação).
