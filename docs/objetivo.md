# Objetivo estratégico — Torre de Controle

> **Status: hipótese do Ti, não validada com a CEO.** A diretoria compartilha pouco da estratégia macro e costuma chegar com a demanda já definida. Este documento reconstrói o objetivo por trás das demandas para que cada entrega some para o mesmo lugar. Atualize o status quando houver validação.

---

## Objetivo presumido

Dar à diretoria do Grupo Soluto **visibilidade confiável e auditável** sobre receita, operação e comercial, do que foi vendido (proposta) ao que foi executado (Way-V), faturado e recebido (Omie), para decidir com antecedência e controlar a execução, agora que a estrutura financeira e operacional foi reorganizada.

## Sinais que sustentam a hipótese

- A CEO montou no Pixoom uma visão de DRE / orçamento de receitas (previsto × realizado por proposta e job) e pediu para validar os números.
- A integração de faturamento Way-V → Omie está sendo reconstruída (três scripts).
- O campo Tipo dos projetos no `OPE.001` (Projeto, Job, Recorrência) está sendo completado a partir das propostas.
- O pedido de dezembro/2026 junta três coisas: represado de jobs, previsão do ano seguinte e renovação de contratos.

## Perguntas que a torre deve responder

| # | Pergunta | Domínio |
|---|----------|---------|
| 1 | Quanto vamos faturar neste mês e no ano, e com que grau de confiança? | Financeiro |
| 2 | Quanto está vendido e executado, mas ainda não faturado (represado)? Por quê? | Operacional × Financeiro |
| 3 | Quais contratos de recorrência vencem e qual o risco de não renovar? | Comercial |
| 4 | A previsão do ano é coerente com o histórico de cada cliente? | Comercial |
| 5 | Os números do Pixoom batem com Way-V e Omie? | Dados |
| 6 | Quais controles falham, onde, e com que impacto? | Controles internos |

## Indicadores norte candidatos `[hipótese]`

- Receita faturada × prevista no mês (por área e por tipo).
- Represado de faturamento (valor e idade).
- Carteira de recorrência ativa e taxa de renovação.
- Cobertura da previsão do ano seguinte (previsto ÷ histórico).
- Índice de notas com vínculo ao job/projeto (qualidade do dado).

Ver `indicadores/arvore.md`.

## Perguntas para validar com a CEO

- [ ] O objetivo acima descreve o que ela quer com o painel do Pixoom?
- [ ] Existe meta de receita para 2027? Por área? Por empresa?
- [ ] Quem decide sobre os números: só a CEO, ou também gestores de área e o financeiro?
- [ ] Qual a cadência desejada (mensal, semanal)? Para qual fórum?
- [ ] Onde a verdade deve morar depois da validação: no Way-V/Omie (e o Pixoom reflete) ou em controles paralelos?

---

*Última atualização: 2026-12-03*
